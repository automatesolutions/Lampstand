# Lampstand offline plan

Status: Checkpoint 0, waiting for your OK. Branch `feat/offline` (from `main` at e3355e5). Nothing installed, nothing committed.

Goal: you open the installed app in airplane mode and read the whole KJV, highlight, take notes, and see your progress. It all saves on your device and syncs when you're back. Features that need the internet say so kindly.

## Decisions for you (with my recommendation)

| # | Question | Recommendation |
|---|----------|----------------|
| 1 | Audio offline in version one? | **Optional, per chapter** ("Save this chapter's audio"), with a size shown first and a cap you set. Not part of the main download. It's Part 3, so it can slip to later without blocking anything. |
| 2 | Bible data pack: new API routes or bundled in app code? | **New read-only API routes**, one request per book, prerendered at build, long cache headers. Bundling 4.6 MB of JSON into the JS would slow every first visit, including people who never go offline. |
| 3 | Plates (5.7 MB) in the offline download? | **Separate, optional checkbox**, off by default. Without them the offline reader shows the chapter with the plate area hidden. |
| 4 | Offline full-text search now or later? | **Later.** Costs are below; the cheapest version is small. |
| 5 | Keep the sync conflict rule (newer copy wins)? | **Yes, keep it.** |
| 6 | (new) Whole-book routes are a deliberate change from `/api/verse/batch`, which caps requests on purpose. OK? | **Yes.** KJV is public domain and already served chapter by chapter. A full download is about 1.4 MB, so even 10,000 downloads is about 14 GB of egress (around $2 on Cloud Run). ESV and NLT never go through these routes. |

## 1. Service worker

**Choice: Serwist in config mode.** Packages (current on npm, Dec 5, 2026), all dev dependencies:

- `@serwist/next` 9.6.0 (Next integration, `SerwistProvider`, `defaultCache`)
- `@serwist/cli` 9.6.0 (the `serwist build` command)
- `serwist` 9.6.0 (the worker runtime)
- `esbuild` 0.28.2 (bundles `app/sw.ts`)

Why config mode and not `@serwist/turbopack`:

- Serwist's docs say config mode works with Turbopack, so we don't need the Turbopack route.
- The Turbopack route serves the worker from `app/serwist/[path]/route.ts`, and its template exports `dynamic`, `revalidate`, and `dynamicParams`. Those segment options don't work with `cacheComponents: true`.
- Its template gets the version from `git rev-parse HEAD`. The Docker build has no `.git` folder (and alpine has no git), so every build would get an empty or random version.
- Config mode runs after `next build`, reads `.next/static`, and writes one plain file, `public/sw.js`.

How it reaches Cloud Run:

- `package.json`: `"build": "next build && serwist build"`. A `serwist.config.js` sets `swSrc: "app/sw.ts"`, `swDest: "public/sw.js"`, `precachePrerendered: false` (otherwise it would try to precache all 1,189 chapter pages), and our own list of pages to precache.
- `Dockerfile`: no change. It already runs `npm run build` in the builder stage and then copies `/app/public` into the image, so `public/sw.js` comes along. The standalone `server.js` serves `public/` files.
- `cloudbuild.yaml`: no change.
- `.gitignore`: add `public/sw.js` and `public/sw.js.map`.
- `next.config.ts` `headers()`: `/sw.js` gets `Cache-Control: no-cache, no-store, must-revalidate` and `Content-Type: application/javascript; charset=utf-8` (from the Next PWA guide).
- The precache version comes from the build's own file hashes, so no git is needed.

Development: the worker is off in `next dev` (`SerwistProvider disable` in development), so dev stays as it is. To test offline, run `npm run build` then `npm start`.

**`experimental.useOffline`: don't enable it.** It's experimental, and it changes how a failed navigation behaves: it holds the navigation pending and retries later. Today a failed client navigation falls back to a full page load, which our service worker can answer with the offline reader. Holding it pending would leave a skeleton on screen. Its connectivity check also counts any answer (including one from our service worker's cache) as "online." We build our own `useOnline()` instead (section 7).

## 2. Caching rules

| What | Strategy | Cache |
|------|----------|-------|
| App shell: `/_next/static/*` JS and CSS, fonts (`/_next/static/media`), icons, brand images, `manifest.webmanifest` | Precache (2.84 MB raw today: 1.57 MB JS and CSS, 1.26 MB fonts and media) | precache |
| These pages, precached at install: `/`, `/read`, `/notes`, `/me`, `/plans`, `/streak`, `/circles`, `/welcome`, `/start`, `/goal`, `/read/offline`, `/~offline` | Precache, then network-first when online | precache |
| Other KJV HTML pages and RSC requests (`/read/kjv/...`, plans, and so on) | Network-first, 3-second timeout, then the cached copy, then the fallback below | `pages` (limit 60 entries, 30 days) |
| `/read/esv/*` and `/read/nlt/*` pages and their RSC | **NetworkOnly, never cached** (licensed text). Offline, they go to the offline reader in KJV | none |
| Plates `/plates/*.webp` and their `/_next/image` versions | Cache-first (only filled if you choose plates, or as you view them) | `plates` (66 entries) |
| `/api/*` (including the new offline routes, see below), `*.supabase.co`, `/auth/*`, anything with an `Authorization` header, ESV, NLT, and AI responses | **NetworkOnly** | none |
| Natural voice mp3s | Not cached by the worker. Saved on purpose into IndexedDB (Part 3) | none |

The Bible data pack lives in IndexedDB and the pages read it directly, so the worker doesn't keep a second copy. The pack routes send `Cache-Control: public, max-age=31536000, immutable` and carry a version in the URL, so the browser's own HTTP cache handles repeats.

Offline navigation fallback, in order:

1. A cached copy of that page.
2. A reader URL (`/read/<version>/<book>/<chapter>`): redirect to `/read/offline?book=<slug>&chapter=<n>` (and `&verse=` if present).
3. Anything else: `/~offline`.

**`/~offline` copy:**

> **You're offline**
> This page isn't saved on this device yet. Your Bible, notes, and highlights are still here, and we'll sync them when you're back.
> [Open your Bible] [Go to Today]

(If the Bible isn't downloaded, "Open your Bible" goes to the last chapter you read, if it's cached.)

## 3. Offline reading

The reader page is server-rendered from `content/`, so the worker alone can only replay pages it already has.

**Measured from the production build I ran today (`npm run build`, `.next/server/app/read/kjv`):**

| | Option A: data pack in IndexedDB | Option B: cache rendered pages |
|---|---|---|
| Download | **1.40 MB** gzipped (KJV 1.27 MB, chapter notes 0.10 MB, speaker colors 0.03 MB) | **22.2 MB** gzipped (HTML 15.7 MB, RSC 6.5 MB, for 1,256 prerendered files) |
| On the device | about **4.6 MB** (KJV 4.21 MB, notes 0.24 MB, speakers 0.15 MB) | about **96 MB** (HTML 73.8 MB, RSC 21.9 MB) |
| One chapter | Genesis 1 is about 4 KB of text | Genesis 1: 65 KB HTML plus 20 KB RSC. Psalm 119: 149 KB plus 31 KB |
| After a deploy | Still valid. Only re-downloads a book if its content changed | **All 1,189 pages go stale.** They point to old JS files, so they must be downloaded again after every deploy |
| Plates | Optional, 5.69 MB | Optional, 5.69 MB |

**Recommendation: Option A.** About 16 times less to download, 20 times less on the device, and it survives app updates.

How Option A works:

- **New route `app/read/offline/page.tsx`** (a static client page, precached). It reads `book`, `chapter`, and `verse` from the URL, loads that book from IndexedDB, and renders the **existing `Reader`** with the same props the server page builds: verses, `chapterNote`, speaker spans, `contextCard` (already in the client bundle), `prev`/`next` from `lib/bible/refs`, and version KJV. No second reader to maintain.
- **Links stay inside the offline reader.** Today `Reader`, `BookPicker`, the Read tab, Notes, Today, plans, and the palette build links with `readerHref()`. I'll add a small `useReaderHref()` hook: online it returns the normal URL; offline, with the book downloaded, it returns the `/read/offline?...` URL. Prev/next, the chapter picker, and swipes then move between chapters with the Next client router and no network. If a link still points to a normal reader URL while offline, the Next router fails the RSC request and falls back to a full page load (I'll confirm this in Part 2), and the worker redirects that to the offline reader. Both paths end at a real URL that matches what's on screen, so the router never gets confused.
- **If the book isn't downloaded:** the offline reader says "This book isn't saved on this device yet. Download the Bible on the Me tab while you're online so you can read anywhere." Chapters you already opened online still come from the page cache.
- **Read tab offline:** it's already a client page from the store, so the shelves, chapter grid, and progress work. Tapping a chapter goes to the offline reader.
- **ESV or NLT saved as your version while offline:** the offline reader shows KJV with one line above the text: "You're offline, so this is the King James Version. The ESV comes back when you're online." (NLT the same.) Your saved version doesn't change, and any read you finish is recorded as KJV, which is the truth.
- **When you're back online** the offline reader shows "You're back online. Open the full chapter" so you can return to the normal page. It doesn't jump on its own.

**The data pack routes** (Node runtime, read-only, prerendered at build when Next allows it):

- `GET /api/offline/manifest`: pack version (a hash of the content), and per book: code, name, bytes, and its own hash. Plates listed with their sizes.
- `GET /api/offline/book/[book]?v=<hash>`: `{ code, kjv: string[][], notes: {...} | null, speakers: {...} | null }` for one book, read from `content/kjv`, `content/chapters`, and `content/speakers/<BOOK>.json` only. **Never `content/speakers/draft-god/`**, `report.json`, `xrefs`, `quiz`, or `explanations`. Same loaders the server reader uses, so the data is identical.

A vitest test checks that for several chapters (Genesis 1, Psalm 119, Obadiah 1, John 3, Revelation 22) the pack gives the same verses, note, and speaker spans as `kjvLocal`, `chapterNote`, and `chapterSpeakers`.

## 4. Download control

**Me tab**, a new row under the App row: "Bible on this device."

- Before: "Download the King James Bible to read without a connection. About 1.4 MB to download, 4.6 MB on your device." Checkbox: "Include book illustrations (5.7 MB more)." Button: **Download**.
- During: a progress bar, "23 of 66 books, 0.5 of 1.4 MB," and **Pause**. Paused: **Resume** and **Cancel**.
- Done: "Saved on this device. 66 books." and **Remove offline Bible** (with a confirm sheet).
- Resume after interruption: each book is written to IndexedDB in one transaction and marked done, so a closed app or a dropped connection resumes from the next missing book. If you started a download and it didn't finish, it resumes quietly the next time you open the app online.
- New content (a fixed chapter note, for example): the manifest hash changes, and only the changed books download again.
- Persistent storage: when the download starts we call `navigator.storage.persist()`. If the browser says no: "Your browser may clear this download if your device runs low on space. Installing Lampstand makes that less likely." The download still runs. We also show `navigator.storage.estimate()` if space is tight.

**Today, once**, after the app is installed and the Bible isn't downloaded yet: a small card, "Read without a connection. Save the whole King James Bible on this device. About 1.4 MB." [Download] [Not now]. It never blocks reading and doesn't come back after "Not now."

## 5. Reading, Go to, and search offline

- **Go to palette** (`components/palette/CommandPalette.tsx`, `lib/palette.ts`): book and verse parsing is already local (`lib/bible/parse.ts`). Only the destination changes, through `useReaderHref()`.
- **Today "Up next" excerpt**: read from the pack when it's on the device (online or offline, which also saves a request), otherwise the current fetch.
- **Notes tab highlight text**: from the pack when present, otherwise `/api/verse/batch` as now.
- **Chat verse cards**: from the pack when present.

**Offline full-text search (not built unless you say so):**

- Cheapest: scan the 4.1 MB of text already in IndexedDB on each search. No index, no extra download. About 50 to 150 ms per search on a mid-range phone (an estimate I'd measure first).
- Faster: a word index of the 31,102 verses (about 790,000 words, around 13,000 distinct). About 1.5 MB raw, 0.8 MB gzipped, built on the server at build time in a second or two, or on the phone after download in a few seconds.

## 6. Audio offline

- **Device voice:** already works offline if the phone has an English voice. If `speechSynthesis.getVoices()` has none, the Listen player says: "Your device has no English voice installed, so it can't read aloud right now. You can add one in your phone's settings."
- **Natural voice, not saved, while offline:** "The natural voice needs a connection for this chapter. Your device voice is reading instead." (The player already falls back; this makes the reason clear.)
- **Optional "Save this chapter's audio for offline"** (Part 3, if you say yes): a button in the Listen player once a recording exists, with its size first ("Save for offline, 1.4 MB"). Saved as a Blob in IndexedDB with its verse timings, played from a blob URL so seeking and the verse underline work. Me tab: "Audio on this device" list with sizes and Remove, and a cap you choose (default 100 MB; when full, it asks before removing anything).
- **Full-Bible size estimate:** I couldn't read the real bucket sizes (reading them needs the Supabase secret key, which I didn't use). From the text: KJV has 4.11 million characters and 790,000 words. At 32 kbps (4 KB per second) and normal narration speed (150 words a minute, or about 15 characters a second), that's **75 to 88 hours, so about 1.1 to 1.3 GB**. Your 1 GB guess is close but a bit low. An average chapter is about 1 MB; John 3 about 1.4 MB; Psalm 119 about 3.8 MB; Psalm 117 about 50 KB. Audio stays out of the main download. If you want a real number, you can run a read-only size query in the Supabase dashboard, or tell me it's fine to use the secret key for one read-only listing.

## 7. Offline writes

What already works (I'll prove it with a test before changing anything): the store (`lib/store/index.ts`) saves every change to `localStorage` right away, and `lib/sync` merges and pushes when it can. Highlights, notes, reads, position, goals, and settings all go through that path.

**Test (Part 4):** a vitest that starts signed in with a fake Supabase client, goes offline (fetch fails), adds a highlight and a note, finishes a chapter, and changes text size, checks they're in the store and in `localStorage`, then comes back online and checks every row was pushed once, with nothing lost or duplicated. Plus a manual check in the browser.

**Real gaps:**

1. **Starting the app already offline.** `known` stays `null` until a pull succeeds, so pushes wait. That's safe: nothing is lost, and the `online` event runs a full sync. **Gap:** with Wi-Fi but no internet, no `online` event ever fires, so sync waits until the tab is hidden and shown again. Fix: retry with backoff after a failed sync, and sync when `useOnline()` confirms you're back.
2. **Session expired while offline.** Supabase keeps the session through network errors and refreshes when it can. If the refresh token is no longer valid when you reconnect, Supabase signs you out. Local data stays in `localStorage` (sign-out doesn't clear the store), and it merges up on the next sign-in. Fix: show "Sign in again to sync 4 changes." instead of silently stopping. I'll test this.
3. **`localStorage` full (about 5 MB).** `persist()` ignores the error, so changes live in memory and are **lost when the app closes**, with no warning. Today's state is small (the Bible pack goes to IndexedDB, not here), but years of notes and summaries could reach it. Fix: catch `QuotaExceededError` and show "Your device is out of space for Lampstand, so new changes can't be saved. Free up space, or sign in so they're kept in your account." Moving the store to IndexedDB is left out of version one.
4. **Clock differences.** The rule compares ISO times, so a device whose clock runs ahead wins ties it shouldn't. Rare and small (same item, edited on two devices within the clock gap). No change.
5. **Unsynced-changes count.** Nothing counts them today. Fix: when `known` exists, count `changesToPush(local, known)`; when it doesn't (started offline), count items changed after the last successful sync time, which we'll save on the device. Shown in the offline indicator, signed in only. Guests see "Saved on this device."

**Conflict rule, restated:** your reads, goals, notes, and highlights from every device are combined. When the same note or highlight exists on two devices, the newer copy wins (a note's last edit time, a highlight's creation time). Deleting a note or highlight is remembered and removes it everywhere. Settings, your reading position, and your reading round take whichever side changed most recently. **Recommendation: keep it.** It already fits offline use, because every change carries its own time and nothing depends on the order changes arrive.

## 8. Online-only screens

One hook, one component:

- `lib/offline/online.ts`, `useOnline()`: starts from `navigator.onLine`. Because that can say "online" on Wi-Fi with no internet, we confirm with `HEAD /api/ping` (a new tiny route, `204`, `no-store`, never cached by the worker, 4-second timeout) on the `online` event, when the tab becomes visible, after any failed request, and every 15 seconds while offline. One shared state for the whole app.
- `components/OfflineNotice.tsx`: a quiet card (surface fill, cloud-off icon, one sentence, optional action). It replaces the part of the screen that needs the network, never the whole app.

| Screen or action | Where it shows | Notice |
|---|---|---|
| Circles tab (`/circles`) | In place of the Circle list | "Circles need a connection. Your reading, notes, and highlights still work, and your Circles will load when you're back." |
| A Circle (`/circles/[id]`) and chat (`/chat/[id]`) | Above the messages; the composer is disabled | "This chat needs a connection. New messages will load when you're back." |
| Join a Circle (`/circles/join`) | In place of the join card | "Joining a Circle needs a connection. Open this link again when you're back online." |
| Bible challenges (`/challenge/[id]`, `/challenge/set/[id]`, challenge section in chat) | In place of the game | "Bible challenges need a connection. Try again when you're back." |
| Explain in depth sheet | Sheet body | "In-depth explanations need a connection. The In this chapter notes are still saved on this device." |
| Pray sheet | Sheet body | "Writing a prayer needs a connection. You can still pray in your own words, and this will be here when you're back." |
| Make a song sheet | Sheet body; button disabled | "Making a song needs a connection. Try again when you're back." |
| Google and email sign-in (`AccountSheet`, `GoogleSignIn`, welcome) | Under the buttons; buttons disabled | "Signing in needs a connection. Everything you do now is saved on this device and will sync after you sign in." |
| Natural voice recording (Listen) | Player status line | "The natural voice needs a connection for this chapter. Your device voice is reading instead." |
| Share to a Circle, invites, nudges | Sheet status line | "Sharing needs a connection. Try again when you're back." |
| Feedback (`components/Feedback.tsx`) | Under the buttons; typed text kept | "Sending feedback needs a connection. Try again when you're back." |
| Delete account | Confirm sheet | "Deleting your account needs a connection." |
| Highlight summaries (Notes) | Row footnote | "A summary will appear when you're back online." |

No screen should show a spinner that never ends: every online-only screen checks `useOnline()` before it starts loading, and existing loaders stop when it turns false.

## 9. Offline indicator

`components/OfflineIndicator.tsx`, mounted once in `app/layout.tsx`.

- Offline: a 24px strip attached to the top of the tab bar on phones (so it never covers text, the verse bar, or the Listen player), and at the bottom of the side rail from 960px. Text: "Offline" or "Offline · 3 changes to sync" (signed in) or "Offline · Saved on this device" (guest). Muted text on `surface`, works in Day and Night, `role="status"`.
- The tab bar's height variable grows by 24px while it shows, so the reader's thumb bar and page padding move up with it (DESIGN.md §5.1, bottom padding rule).
- Back online: "Back online, syncing" for about 2 seconds, then it hides. With reduced motion it appears and hides without sliding.
- Screens without a tab bar (onboarding) get the same text as a small pill under the top safe area.

## 10. Updates

- `skipWaiting: false`, `clientsClaim: true`, `reloadOnOnline: false` (never reload in the middle of a chapter).
- A new worker installs in the background and waits. The app shows a quiet card on Today and Me, and a small line in the Me tab's App row: "A new version of Lampstand is ready. Refresh when you're done reading." [Refresh]. Never inside the reader.
- Refresh tells the waiting worker to take over, then reloads once.
- The old worker keeps the old JS files in its precache until you refresh, so an open page doesn't break when Cloud Run starts serving the new build.

## 11. Files

**Add**

- `serwist.config.js`: Serwist build config.
- `app/sw.ts`: the service worker (precache, rules above, fallbacks, ESV/NLT exclusions, update message).
- `components/ServiceWorker.tsx`: `SerwistProvider` registration (off in dev) and the update prompt state.
- `app/~offline/page.tsx`: offline fallback page.
- `app/read/offline/page.tsx` and `components/reader/OfflineReader.tsx`: the offline reader around the existing `Reader`.
- `app/api/offline/manifest/route.ts`, `app/api/offline/book/[book]/route.ts`: the data pack.
- `lib/offline/pack.ts` (server: builds one book's pack from the existing loaders) and `lib/offline/pack.test.ts` (pack equals live provider).
- `lib/offline/db.ts`: IndexedDB (database `lampstand-offline`, version 1, stores `books`, `meta`, `audio`; upgrades run per version step, never deleting data they don't own).
- `lib/offline/download.ts`: download manager (progress, pause, cancel, resume, remove, persist request).
- `lib/offline/online.ts`: `useOnline()`.
- `lib/offline/reader-href.ts`: `useReaderHref()`.
- `app/api/ping/route.ts`: connectivity check.
- `components/OfflineNotice.tsx`, `components/OfflineIndicator.tsx`, `components/OfflineBibleRow.tsx` (Me tab), `components/OfflinePromptCard.tsx` (Today).
- `lib/sync/offline.test.ts`: the offline edit and reconnect test, plus the pending count.
- Part 3 only: `lib/offline/audio.ts`, `components/reader/SaveAudioButton.tsx`, `components/AudioOnDevice.tsx`.

**Change**

- `package.json` (build script, dev dependencies), `.gitignore`, `next.config.ts` (`/sw.js` headers).
- `app/layout.tsx` (register worker, indicator).
- `components/reader/Reader.tsx`, `components/BookPicker.tsx`, `app/(tabs)/read/page.tsx`, `components/palette/CommandPalette.tsx`, `app/(tabs)/page.tsx`, `app/(tabs)/notes/page.tsx`, `app/(tabs)/plans/[slug]/PlanDetail.tsx`, `components/StartOver.tsx`, `components/lamplighters/ChatScreen.tsx`, `components/lamplighters/SharedHighlights.tsx`: use `useReaderHref()` and, where noted, the pack. `Reader` also gets an optional `notice` line and a way to hide the plate.
- `components/reader/Listen.tsx`: no-voice message, offline natural voice line (and saved audio in Part 3).
- `app/(tabs)/me/page.tsx`: Bible on this device row, update line.
- `components/ui/TabBar.tsx`: room for the status strip.
- `lib/store/index.ts`: report a full `localStorage` instead of ignoring it.
- `lib/sync/index.ts`: retry with backoff, sync on confirmed reconnect, pending count, last sync time, "Sign in again" state.
- Online-only screens from section 8.
- `README.md`: "Using Lampstand offline."

**Left out of version one:** full-text search, moving the store from `localStorage` to IndexedDB, Background Sync API (not on iPhone), downloading all audio at once, offline ESV or NLT (license), offline Explain, quiz, and cross-references, push notifications.

## 12. Risks and open questions

- **The five decisions at the top, plus #6** (whole-book routes).
- **iPhone storage:** Safari can clear storage for sites that aren't installed after about seven days without a visit. Installed home-screen apps keep it. The download row will say so on iPhone when Lampstand isn't installed.
- **Next 16.4 behavior to confirm in Part 2:** that a failed client navigation falls back to a full page load when `useOffline` is off. If it doesn't, `useReaderHref()` already covers every link we control.
- **`serwist build` with Turbopack output:** Serwist says it works. If it doesn't read the Turbopack build correctly, the fallback is to list `.next/static` ourselves in `serwist.config.js`. I'll find out on the first build in Part 1 and tell you.
- **Audio size** is an estimate (section 6) until someone reads the bucket.
- **Old copy:** `lib/sync/index.ts` has "Couldn't sync just now", which DESIGN.md §9 says to avoid. I'll fix that line while I'm in the file unless you'd rather I didn't.
