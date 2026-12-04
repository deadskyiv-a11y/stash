# Stash: handover

Rewritten 19 November 2026 by Claude Code at the end of the day Stash went live.
Read this whole file before doing anything.

## 1. Where things stand

Stash is live and Kofi uses it. All three phases of the spec are built.

- **Live address:** https://stash-gamma-jet.vercel.app
- Every push to `main` deploys to production.
- There is no job in progress. Wait for Kofi to ask for something, or pick from section 7 with
  his go-ahead.

After any push, tell Kofi to reload Stash (Cmd+R, or pull down on the phone). An open tab keeps
running the old version and he will not see the change.

## 2. What Stash is

A private, single-user web app. Kofi saves links, images and notes. The app reads each
save, files it into a cluster on an infinite white canvas, and finds things by meaning.

- Owner and only user: Kofi Nsiah, `deadskyiv@gmail.com`.
- He is not a technical user. Explain in plain words. Tell him what to do. Do not offer menus.
- He writes with no em dashes. Follow that in anything he will read.
- Do not delete, move or change anything outside this project without asking him first.

Design and product decisions are settled. Do not redesign. The sources of truth:

| What | Where |
| --- | --- |
| Product and design spec | https://claude.ai/artifact/KHZVqUGAKpcvksGphvd4MJ |
| Figma spec sheet (tokens, type, components) | https://www.figma.com/design/0hRKFxW4vgoYaVmFVdFPzv |
| Approved clickable prototype, "Plain white" page | https://claude.ai/artifact/Sqi4x9ueW7bj3jmvQvKQkC |
| Logo | `public/logo.svg`, `components/Logo.tsx` |

The look in one line: plain white ground, bare images with no captions or borders,
grey pill controls with no shadow, ink for the active control only, no accent colour.
Tokens are in `app/globals.css` under `:root`.

## 3. What is set up

- **Code:** `github.com/deadskyiv-a11y/stash`, branch `main`. Next.js 16, React 19, TypeScript.
- **Vercel:** team `kofi-s-projects3` (id `team_2j4o0fy8gK3q5QZxhEbVRepi`), project `stash`
  (id `prj_EKJ2fV8Dn4w7oiuIAj9fzkRdAs47`), framework set to `nextjs`, connected to the GitHub
  repository. `stash.vercel.app` belongs to someone else. Ours is `stash-gamma-jet.vercel.app`.
- **Supabase:** project **Stash**, ref `drvmlzjpdvifdmlsnyku`, region `eu-west-2`, organisation
  `wwubfxtegapykaulntpq` (the paid one, shared with Adwene and client projects).
  - Migrations `0001_init.sql`, `0002_file_path.sql` and `0003_form_and_excerpt.sql`, `0004_photos.sql`, `0005_photo_film.sql`, `0006_photo_tags.sql`, `0007_photo_projects.sql`, `0008_save_recipe.sql`, `0009_photo_view.sql`, `0010_photo_archive.sql` and `0011_project_orders.sql` are applied.
  - Edge function `embed` is at version 2, JWT verification on, and answers only the owner.
  - `private.allowed_emails` holds one row: `deadskyiv@gmail.com`.
  - Site URL and Redirect URLs point at the live address.
  - New sign-ups are **off**. Kofi's own sign-in is unaffected.
  - The Magic Link email template was changed by Kofi to include the 6-digit code
    (`{{ .Token }}`). This lives in the Supabase dashboard, not in the repository.
- **Environment variables in Vercel** (names are in `.env.example`): the two Supabase values,
  `NEXT_PUBLIC_APP_NAME`, and `ANTHROPIC_API_KEY` (Sensitive, typed in by Kofi).
  `.env.local` on this Mac has an empty `ANTHROPIC_API_KEY`, so AI features cannot be run locally.

Rules for the Anthropic key: Kofi types it into the terminal himself. Never write it to a file
in the repository, never echo it, never commit it.

## 4. What the app does now

**Saving**
- Paste or drop anywhere, or use the Save box. Links, notes, images and PDFs (up to 20 MB).
- A PDF is kept in the bucket as `<user id>/<save id>.pdf` (`file_path` column). The AI reads
  the PDF itself (up to 15 MB) for title, summary, facts and filing. "Open PDF" in the side
  panel opens it. Its tile shows the first page: the browser draws it with `pdfjs-dist`
  (`lib/pdf-cover.ts`) and uploads it with the save. No full text is extracted.
  Saving and opening are confirmed by Kofi. The cover is tested only on this Mac.
- iPhone share sheet: an Apple Shortcut on Kofi's phone opens
  `https://stash-gamma-jet.vercel.app/#save=<encoded link>`. The app saves the link on load and
  cleans the address. It rides on the browser's own sign-in, so it opens Stash each time.

- Laptop browser button: "Save to Stash" in the logo menu is a bookmarklet Kofi drags to his
  bookmarks bar. It opens `/#save=<link>&img=<picture>` in a new tab, passing the page's
  `og:image` or video poster as his own browser saw it. The server uses that picture only when
  it could not get one itself. Untried, and unverified for TikTok.
- Quotes: with text highlighted on the page, the same button adds `&q=<text>&t=<page title>`.
  Stash saves that as a note that keeps the page's address as its source. Untried. Kofi must
  drag the button to his bookmarks bar again after any change to the bookmarklet code.
- Kofi uses Arc, which has no bookmarks bar. `extension/` is a small Chrome extension that does
  the same job as the bookmarklet: toolbar button or Option+Shift+S. Loaded unpacked from this
  folder, so it must stay where it is. Untried.
- Spotify saves also carry the artist, year and track list, read from Spotify's public embed
  page (`spotifyDetails` in `lib/fetch-page.ts`). Confirmed by Kofi.

**Pictures for links**
- Ordinary sites: the page's own preview image.
- YouTube, Instagram, Vimeo, Spotify: each platform's official oEmbed address, tried before the
  page itself (`OEMBED` list in `lib/fetch-page.ts`). YouTube uses the full-size thumbnail when
  the video has one.
- IMDb links: IMDb puts a robot check in front of its pages, so the title, plot and poster come
  from OMDb by IMDb number (`fromOmdb` in `lib/fetch-page.ts`, key `OMDB_API_KEY` in Vercel).
- **No picture on the page: Stash takes a screenshot** (`lib/screenshot.ts`, added 22 November 2026).
  A headless browser (`puppeteer-core` with `@sparticuz/chromium`, bundled through
  `outputFileTracingIncludes` in `next.config.ts`) opens the page and pictures the top 1280 by
  800. Every request the page makes passes the same public-address test as the link fetcher.
  It gives no picture for an error page, a robot check (matched by page title), a non-HTML
  link, or sites with sign-in walls (Instagram, TikTok, X and others). It adds a few seconds
  to a bare save only. Tested on this Mac against Tweakit and Siteinspire with the installed
  Chrome, and confirmed on Vercel on 22 November 2026.
- **Sites that turn the server away** (a robot check, as Siteinspire does) cannot be pictured from
  the server, and Stash does not try to get round such checks, including through an archive or
  mirror. The last fallback is a **logo tile**: the site's icon from Google's public icon
  service (given the site name only), centred on white (`logoTile` in `lib/process.ts`). Icons
  under 64px are not used, so a few sites still fall back to the text tile. Confirmed on
  Vercel: the screenshot browser works there (Tweakit, Cargo). The logo tile is untried live.
- **A link that is itself a PDF** is fetched and kept like a dropped PDF (`fetchPdf` in
  `lib/fetch-page.ts`, up to 20 MB): the row becomes kind `file` and keeps the link as its
  source, the AI reads the document, and the browser draws the cover afterwards (`coverPdf` in
  `components/App.tsx`). Signed download links expire, so an old one cannot be fetched later.
  Detection is tested on this Mac. The full save is untried.
- **The extension saves in the background (v1.4).** With the share key it opens Stash in a tab out
  of sight, waits for the page to mark `data-saved` on its root element ("1" saved, "0" failed,
  "ask" for a wrong key), then closes the tab and shows a tick on its button. On failure it
  brings the tab forward. Without a key it opens in front, as before, and learns the key. Untried.
- The Arc extension (v1.3) sends its own screenshot of the visible tab when a page has no
  preview picture (`&shot=`), which works where a site turns the server away. Untried.
- Tracking codes (`utm_*`, `fbclid`, `gclid` and similar) are stripped from saved links.
- Anything else that comes in bare: open the save and paste, drop or choose a picture
  ("Add picture" / "Change picture"). The AI re-reads the save with that picture and updates
  title, summary, tags, group and search.
- **TikTok has no automatic picture.** See section 7.

**Filing**
- The AI files by subject (Travel, Film, Design), never by format or source. It writes in
  English whatever language the item is in, and keeps names as they are.
- A long caption is never used as the title. Only its first line is passed as the working title.
- "Move to a group" in the side panel files a save by hand and pins it.
- **Pin** keeps a save in its group. Tidy and re-reads never re-file a pinned save. The **Pinned** button (bottom bar on the laptop, a chip on the phone) shows only pinned saves. Added 4 Dec 2026, not yet tried on the live site. A save moved by hand is pinned too, so it shows there as well.
- **Tidy** (beside "See all") asks the AI to merge duplicate groups and rehome Unsorted saves,
  moving as little as possible. One AI call over the newest 400 unpinned saves.
- Sub-groups show only once a group has 6 or more saves, and only for sub-groups of 2 or more.
  This is a display rule in `lib/layout.ts`. The stored sub-group is never rewritten by it.
- A new save sits under "Inbox" while it is read, then travels to its group (0.8 seconds).

**Recipes**
- When a save is about cooking a dish, the AI sets `form` to `recipe` and writes the recipe into
  the `recipe` column: dish, serves, time, ingredients with amounts, numbered steps. The panel
  shows it under the picture. `RECIPE_RULES` and `parseRecipe` in `lib/ai.ts`.
- **The AI does not watch the video.** It has the caption or description and the cover picture.
  It keeps what the post gives and fills gaps from its own knowledge of the dish. `basis` records
  which: `post` or `ai`, and the panel says so plainly. Do not remove that line.
- Instagram captions often hold the whole recipe. YouTube gives only a title through oEmbed, and
  TikTok gives nothing, so those are mostly the AI's own version. The YouTube Data API (free
  key, his existing Google Cloud project) would give video descriptions. Offered, not built.
- "Write out the recipe" appears on a food-related save with no recipe, for older saves or ones
  the AI did not spot (`makeRecipe` in `lib/process.ts`).
- Untried on the live site.

**Voice notes**
- "Record" in the Save box (New note on the phone) records in the browser. Audio files can also
  be dropped in or chosen. A voice note is a note whose `file_path` is the recording and whose
  text is the transcript (`form` = `voice`). The side panel plays it back.
- Transcription is OpenAI (`lib/transcribe.ts`, key `OPENAI_API_KEY`, model
  `gpt-4o-mini-transcribe` unless `OPENAI_TRANSCRIBE_MODEL` says otherwise). With no key or a
  failed call, the recording is still kept and plays, with no text, filed under Unsorted.
- Kofi recorded one note and says it transcribed and filed. He deleted it before it could be
  checked in the database. Accuracy on Twi or Ga words is still unknown.

**How kinds look different** (Kofi asked for this on 19 November 2026; it bends the spec's
"no captions on the canvas" rule for articles only)
- Articles show a caption under the picture: headline, the page's opening words (`excerpt`,
  else the summary) and the site. The AI labels each new save's `form` (article, video, music,
  film, other). Older saves with no label count as articles unless they came from a media site.
  Rules are `isArticle` and `CAPTION_H` in `lib/layout.ts`, styles are `.cap` in `globals.css`.
- Films, videos and music stay as bare pictures.
- Quotes (a note with a source address) are grey with a quotation mark and the site name.
  Notes Kofi types stay yellow.
- An article's panel lists the quotes taken from its page. A quote's panel has "Open the
  article" when that page is saved too. Pages are matched by `samePage` in `lib/layout.ts`.
- Seen on this Mac with made-up saves. Not yet seen on the live site.

**Finding**
- Search as you type, by words and by meaning.
- A question plus Enter gives a written answer of up to three sentences, with the source saves
  listed as buttons. It answers only from the saves.
- Click a group name to focus it. Click it again, or "See all", to go back.

**Sign-in**
- Email with a 6-digit code typed into the app, or the link opened once. The code is the
  reliable route: a link works only once, in whichever window opens it first.

**Phone** (rebuilt 20 November 2026; Kofi asked for a layout made for a phone, even with fewer features)
- `usePhone` (`lib/use-phone.ts`, screens up to 640px) switches both rooms to a phone layout.
  All phone styling is one block in `globals.css`, headed "Phone".
- One white header holds everything pressable: logo (menu), one or two buttons, the search box,
  and one sliding row of chips. No bottom bar, no canvas, no side panels. A panel fills the
  screen with a sticky Back button.
- **Stash:** `components/Feed.tsx`, saves in two columns, newest first. Chips are the groups,
  biggest first. Paste and New note in the header. Gone on the phone: canvas, zoom, Canvas and
  List switch, type filters, Tidy.
- **Photos:** three-column square grid by month. Chips are All, each project, "4★ and up" and
  Archive. Large view: swipe between photos, native pinch to zoom, Archive, Details, Close.
  Gone on the phone: Select and bulk edit, Order, Contact sheet, Export, Map, grouping by
  place or subject, Load the original.
- **Home screen app.** `app/manifest.ts`, `app/apple-icon.png` and `public/icon-*.png` let Kofi add
  Stash to his iPhone home screen and open it full-screen. A home-screen app keeps its own
  sign-in, separate from Safari, so he signs in once inside it with the emailed code. The share
  Shortcut still opens Safari, which is signed in separately. Whether Google's Drive sign-in
  window works inside the home-screen app is unknown.
- This matches the spec's "no canvas on the phone". The earlier phone canvas is gone.
- Checked on a phone-sized screen on this Mac with sample content. Not yet seen on his phone.

## 4b. The photo room (started 19 November 2026)

A separate page, `/photos`, for sorting Kofi's selected photographs for his photo book. It shows
no Stash saves, and Stash shows no photos. Switch with the Photos pill by the logo or Option+P.

- **Originals go to Kofi's Google Drive**, straight from the browser, into
  `Stash Photos / <year> / <year-month> /` by the date the picture was taken. Stash asks only for
  the `drive.file` permission, so it sees only files it created. `lib/drive.ts`.
- **No secret and no server.** The browser gets a one-hour pass from Google and keeps it in the
  tab. Kofi clicks Connect again when it runs out. Needs `NEXT_PUBLIC_GOOGLE_CLIENT_ID`.
- **Stash keeps a 640px thumbnail** (`<user id>/photos/<id>.jpg` in the `saves` bucket) and a row
  in `public.photos`: date taken, GPS, typed place, camera, lens, settings, Lightroom rating and
  keywords, and the Drive link and folder. `lib/photo-read.ts` reads these with `exifr`.
- A batch can be given one typed place, for cameras with no GPS.
- **Select** (bottom bar) lets him pick several photos: tap, Shift-click for a run, or "Select
  these" beside a group heading. A panel then sets Place, Camera, Lens or Film on all of them.
  On the phone that panel is a sheet across the bottom. Untried.
- **Places are real map positions.** The place box offers real places as he types (Photon, a free
  OpenStreetMap lookup, called from the browser: `lib/places.ts`). Picking one stores its
  position. The panel shows a small grey map with a pin; clicking the map moves the pin. A photo
  with GPS and no name gets its name looked up. `components/PlaceMap.tsx`. The map is a fixed
  grid of OpenStreetMap tiles with zoom buttons and no dragging. Tested on this Mac, not yet
  with a real photo. A Map view of the whole collection was offered for later.
- In a photo's panel Kofi can type over Taken (date), Place, Camera, Lens and Film, for what the
  file does not say. He scans film, so those files arrive with no camera and the wrong date.
  Changing the date does not move the original in Drive.
- RAW and HEIC: the original always uploads. The thumbnail comes from the preview inside the
  file when the browser cannot open it. Untested on Kofi's camera.
- Grid grouped by Date or Place. Removing a photo removes it from Stash only, never from Drive.
- **Step 1 is built. Reading a JPEG's details and thumbnail is tested on this Mac. Nothing that
  touches Drive has been run.** Kofi's plan: mostly high-quality JPEG exports from Lightroom,
  thousands of pictures over time.
- **Step 2 is built (19 November 2026), untried on the live site.** The AI reads each thumbnail
  (`/api/photos/tag`, `tagPhoto` in `lib/ai.ts`) and writes a subject, tags and a one-line
  description. The page queues every photo not yet read, one at a time, on load and after a
  deposit. Group by Date, Place or Subject. The search box filters by words across name, place,
  subject, description, tags, keywords, camera, lens, film and month. It is word matching in the
  browser, not search by meaning. Ratings show as a small mark on the tile, can be set with a
  star picker in the panel, and filter from the bottom bar.
- **The AI considers the shoot.** When reading a photo, the tag route tells it how other photos
  taken within three hours either side were filed, and asks it to keep a shoot together. This
  only shapes new readings; photos already read are not re-read. Untried.
- **Large view** (`components/BigView.tsx`). Clicking a photo in the grid opens it full-screen on
  white. Arrow keys or the side buttons step through the photos as currently shown; 1 to 5
  rate, 0 clears; I toggles the details panel; Esc closes. **Zoom** up to 12 times: click a spot
  (2.5 times, click again to fit), pinch on a trackpad, roll a mouse wheel, + and - keys, or the
  buttons. Drag or two-finger swipe to move around. New uploads keep an 1800px preview
  (`view_path`, `<id>-view.jpg`); older photos show their 640px thumbnail, marked "small
  preview". "Load the original" fetches the full file from Drive into the browser, which is
  what makes deep zoom sharp. Zoom, drag and rating keys tested on this Mac with a sample
  picture; Kofi confirmed the view opens. Two earlier versions shipped untested and had bugs.
- **Order within a project.** With a project picked in the bottom bar, an "Order" button shows
  that project's photos numbered in sequence. Drag one onto another: the left half places it before,
  the right half after. The drag is done with pointer events, not the browser's drag and drop,
  because Kofi runs a drag-shelf app that pops up whenever the operating system sees a drag.
  Mouse only; a touch scrolls the page as usual. "Move earlier" and "Move later" in a photo's panel do the
  same one step at a time, for the phone. The order is one row per project in
  `public.project_orders` (a list of photo ids); photos not yet placed follow, oldest first.
  The large view steps through in that order. Untried: drag and drop could not be driven from
  here.
- **Contact sheet.** "Contact sheet" in the bottom bar prints whatever is showing, in the order
  shown: numbered thumbnails with file names and star ratings, 20 to an A4 page, with the
  project name and date at the top. It is a print layout (`components/ContactSheet.tsx`,
  `@media print` in `globals.css`), not a PDF library; Kofi chooses "Save as PDF" in the
  browser's print box. The sheet draws its own 14mm margin (side padding, plus empty table head and foot strips that repeat on every page) with `@page` margin 0, because Kofi's first print came out edge to edge. Layout checked on this Mac by printing a 30-photo sample to PDF. Plain
  on purpose: it is his own photo project, not an Upperfloor client document.
- **Archive.** `archived` on the row. An archived photo leaves the grid, the map, search and the
  large view until "Archive N" in the bottom bar is switched on, which shows only archived
  photos. Archive or restore from a photo's panel, from the large view (button or the X key,
  which then moves to the next photo), or for a selection. The original in Drive is untouched
  and the photo keeps its projects, rating and details. Untried. Photo room only; Stash's saves
  have no archive.
- **Export.** "Export" in the bottom bar zips the originals of whatever is showing; "Export
  these originals" in the Select panel zips a selection. Each original is streamed from Drive
  straight into the zip (`client-zip`, `lib/export-zip.ts`, `streamFromDrive` in
  `lib/drive.ts`), so nothing large is held in memory. In Arc and Chrome the browser's save box
  picks the destination and the zip is written to disk as it goes. Browsers without that box
  (Safari, Firefox) build the zip in memory first, which limits its size. From Order mode the
  files are numbered `001 name.jpg` in sequence. The same bar shows progress, and Stop abandons
  the zip. The zip writing is tested on this Mac with dummy files. Fetching from Drive is not.
- **Upload bar** (`components/UploadBar.tsx`). While a batch uploads, a card under the header
  shows "Uploading 12 of 50", a bar measured in bytes across the whole batch, the current file
  name, megabytes sent, a time-left estimate after the first few seconds, and a Stop button
  that ends the batch after the photo in hand. The Drive upload uses `XMLHttpRequest`, the only
  request type that reports upload progress. The bar's look is checked on this Mac; a real
  batch has not been watched.
- **Drive pass renewal.** A batch starts on a fresh pass, and one about to run out is renewed
  mid-batch. Google renews through a pop-up window, which the browser may block when no click
  led to it. The batch then pauses and a card offers "Connect and carry on" with the photos
  still waiting. Untried. A server-side refresh token would remove the pop-up altogether.
- **Map view** (Grid | Map in the bottom bar). Every photo with a position, passing the current
  search and filters, on a draggable map (`leaflet`, `components/PhotoMap.tsx`). Photos close
  together share one pin with a count; clicking it zooms in, or lists the photos when they sit
  on one spot. A lone pin opens its photo. Photos with no position are counted in a note.
  Tested on this Mac with made-up positions, not on the live site. Leaflet blends tile edges
  with `plus-lighter`, which shows as white seams under the grey filter; `globals.css` overrides it.
- **Projects.** A photo can be in several projects or none (`projects text[]` on the row; the
  list of projects is every name in use). Add or remove from a photo's panel or from a selection
  (`set_photo_project` database function, one call for many photos). Group by Project, or show
  one project with the picker in the bottom bar. Untried.
- Measured cost of reading, on his first 13 photos: about 760 tokens in and 130 out each, roughly
  USD 0.14 per 1,000 photos at Haiku 5.5's listed prices.
- Each row records the tokens its reading used (`ai_in`, `ai_out`).
- **Agreed next steps:** (3) photo book tools such as shortlists, once he
  has used it. Measure the AI cost on his first 50 photos and tell him before he loads many.

## 5. Confirmed, and not yet tried

**Confirmed on the live site**, by Kofi or by checking the database:
sign-in with the code, saving links, notes and images, pale-image edge, search by meaning,
filters, list view, delete (removes the stored file too), YouTube and Instagram pictures,
filing by subject, a French caption filed in English, the iPhone share button, pinch zoom on
the phone, Pin, written answers, sign-ups disabled, and the `embed` lock (the owner gets
embeddings, the public key gets 403).

A stranger's access was proven in SQL with an impersonated token, not with a real second
account: no saves seen, no files seen, inserts and updates blocked.

**Built but never tried by anyone:**
- Pasting or dropping a picture onto an open save, and the AI re-read that follows.
- Move to a group.
- A new save travelling from the Inbox to its group.
- The side panel keeping long text inside its edge.
- Tidy with something real to tidy. Kofi ran it on four well-filed saves and nothing moved.
- Vimeo and Spotify pictures on the live site (they work when run on this Mac).
- The fix for a touch tap landing on the newly opened panel. It was a best guess at what Kofi
  called "a bit buggy" when opening a save on the phone.

## 5b. Review of 20 November 2026

Two reviewers read the code, one for design and one for bugs and security. The lock held: no
way in for anyone but the owner, no secret in the code or its history. What was fixed that day:

- **Link guard** (`lib/fetch-page.ts`): it missed IPv6 forms that carry an IPv4 address, and a
  name could answer "public" to the check and "internal" to the fetch. Every outbound request
  now goes through an `undici` agent that checks the address at the moment of connecting, bare
  IPv6 hosts are refused, and a page or picture over the size limit is refused, not cut short.
  Tested on this Mac, including a name pointing at a live local server.
- **Share key.** `/#save=` used to save anything handed to it, so any web page could plant saves.
  It now saves silently only when the address carries the owner's key (`k=`), kept in his
  Supabase user metadata as `save_key`. Anything else gets a "Save it / Ignore" card. The
  bookmarklet carries the key. The extension (v1.2) reads it from the Stash page the first time
  it is used and keeps it in its own storage. The iPhone Shortcut needs the key typed into its
  address once: "Copy share key" is in the logo menu. Untried.
- `shouldCreateUser` is false. A `Cross-Origin-Opener-Policy` header is set. Upload paths must
  start `upload-`, and ids must be UUIDs. The Drive pass is dropped the same way everywhere.
- **Saves past 1,000** now load (the database returns 1,000 rows a call). Load failures show a
  message, not "Nothing saved yet".
- **A save that fails is removed whole**, files and row, so nothing half made reappears. A
  recording's or PDF's `file_path` is written as soon as the file is in place. Functions run up
  to 300 seconds, and each AI call gets 90 seconds and one retry.
- An image the server cannot open now fails with a message. Changing a PDF's picture no longer
  re-reads it and wipes its facts. Tidy applies moves in groups.
- **Photo room:** a failed record after a Drive upload retries, then removes the original and
  thumbnails. A second batch cannot start over a running one. AI reading stops when the room is
  left. A missing large preview is requested once.

**Design fixes, same day.** Phone: the large view's buttons wrap so Close is reachable, the photo
grid's heading clears the search box, grid pictures keep their shape (`aspect-ratio`, no fixed
width), the selection tray leaves room to scroll, and an empty zoom pill on the map is gone.
Everywhere: ink and grey buttons are one size (44px, 48px in the header), stars and small
buttons meet the 44px rule, unlit stars are a visible grey, disabled buttons are dimmed by one
rule, boxes that drop the browser outline get the inset focus ring, error text and the map
credit link are no longer coloured, the map note sits under panels, the answer card sits over
them, and the bottom bar stops where an open side panel begins. Both rooms now share one header:
the logo opens a menu with Sign out, with Stash and Photos pills beside it. Checked on a
phone-sized screen on this Mac with mock content; not seen on Kofi's phone.

**Not yet fixed, from the same review:**
- Design: canvas tiles cannot be opened by keyboard (the list view can); place suggestions have
  no arrow-key support; bottom-bar toggles show state by colour only; some repeated numbers in
  the stylesheet (header offsets, panel width) could become variables.
- Bugs: signed picture addresses are never renewed (a tab left open overnight shows blanks);
  export fails whole on one missing original and does not name it; a stale search reply can
  replace a newer one; a Drive sign-in window left open hangs a batch; no Content-Security-Policy.
- Dashboard, his to do: longer sign-in codes and shorter expiry in Supabase.

## 6. Things that bit us

- **An empty AI reply means the model ran out of room.** `claude-haiku-5-5` thinks before it
  answers, and thinking counts against `max_tokens`. With a tight cap the reply stops before any
  text, and the code sees "Unexpected end of JSON input". Three of Kofi's first 13 photos failed
  this way, and the unsorted French reel earlier was almost certainly the same fault. Every call
  in `lib/ai.ts` now sets `output_config: { effort: "low" }` and a roomy `max_tokens`. Do not
  tighten those caps to save money; output is billed by what is used, not by the cap.
- The Vercel MCP tool `get_runtime_logs` does show function errors, where the CLI showed nothing.

- **Sign-in emails are capped at about 2 an hour.** Supabase's built-in mailer is shared and
  rate-limited. Do not request sign-in emails to test. The fix, if Kofi ever wants it, is a
  proper email service (Resend) with a verified domain. He was advised to skip it for now.
- **Claude Code cannot sign in as Kofi**, so nothing behind sign-in can be tested from here.
  Check results in the database, check the deployed files for new strings, and ask Kofi to try
  the rest. Say plainly what was not verified.
- **Big platforms hide pictures from servers.** YouTube, Instagram and TikTok send a data
  centre an empty page. oEmbed is the honest way in. Do not pretend to be another company's
  preview robot to get past this.
- **Rows with stored pictures cannot be deleted cleanly from SQL.** The file would be left
  behind. Delete in the app, which removes both.
- The Vercel CLI here is old (58.x) and its log search returned nothing. Do not rely on it.

## 7. Open items

1. **TikTok covers.** TikTok's oEmbed no longer returns a picture or title, and a free preview
   service returned only the logo. Kofi does not want to paste screenshots. The offer on the
   table is a trial of a paid preview service (Iframely was suggested, unverified for TikTok).
   He has not signed up. Ask before adding anything paid.
2. **Dragging a tile to a chosen spot.** The spec imagines it. Pinning today fixes the group,
   not the position. Not built, not asked for yet.
3. **Background save from the share sheet.** Today the Shortcut opens Stash. A silent save
   needs a personal token system. Not asked for yet.
4. **Search threshold is still a guess.** `search_saves` uses `min_similarity = 0.8`, and the
   answer route uses 0.76. Tune against real saves once there are a few dozen.
5. **Every tile is always in the page.** Fine for hundreds of saves. Add on-screen-only drawing
   before thousands. The spec asks for 60 frames a second at 2,000 saves.
6. **Trackpad behaviour** differs from the spec on purpose (wheel and pinch zoom, two-finger
   swipe pans). Kofi has not said whether he is happy with it.
7. **Supabase advisor warning** on `public.is_owner()`. Intended. It returns only whether the
   caller is on the owner list.

## 8. How the code is laid out

| Path | What it does |
| --- | --- |
| `app/page.tsx`, `components/App.tsx` | The whole client app: sign-in, state, command box, answers, filters, list, detail panel, capture, pin, move, tidy |
| `components/Canvas.tsx` | The canvas: camera, drag, pinch, zoom, glide, tiles, labels |
| `lib/layout.ts` | Places tiles into clusters and sub-groups |
| `app/api/saves/route.ts` | Accepts a new link, note or image, or a picture for an existing save |
| `app/api/search/route.ts` | Embeds the query and calls `search_saves` |
| `app/api/answer/route.ts` | Finds the closest saves and asks Claude for a written answer |
| `app/api/tidy/route.ts` | Asks Claude to re-file unpinned saves and applies the moves |
| `lib/process.ts` | Reads a save: fetch page, store preview, ask Claude, embed, update the row. Also `setPicture` |
| `lib/fetch-page.ts` | Fetches pages, images and oEmbed. Blocks private and internal addresses. Keep that guard. |
| `lib/ai.ts` | The three Claude calls: read a save, tidy, answer |
| `lib/server.ts` | Builds a database client that acts as the signed-in user |
| `supabase/migrations/` | Database schema. Add new numbered files. Never edit an applied one. |
| `supabase/functions/embed/` | Edge function that turns text into a 384-number vector. Owner only. |

How it fits together:

- The browser talks to Supabase directly for reading saves, signed image addresses, deletes,
  pin and move. Row-level rules do the protecting.
- The API routes take the user's access token in an `Authorization: Bearer` header and act
  as that user. There is no service-role key in this app. Do not add one.
- Images live in the private `saves` bucket under `<user id>/`.
- To deploy the edge function:
  `supabase functions deploy embed --project-ref drvmlzjpdvifdmlsnyku --use-api`

## 9. House rules for this repository

- Read `AGENTS.md`. This is Next.js 16. Check `node_modules/next/dist/docs/` before using an
  API from memory.
- Run `npx next build` and `npx eslint .` before every push.
- Schema changes go in a new migration file and are applied to project `drvmlzjpdvifdmlsnyku`.
- No secrets in the repository. `.env.example` lists names only.
- Keep the look. If a change would add a colour, a shadow, a border or a caption on the canvas,
  it is against the spec. Ask first.
- Tell Kofi what you did and what you could not verify. Do not report something as working
  unless you ran it.
