# WORKER-KNOWLEDGE.md — KEDIRECTORY EMPLOYEE PORTAL V1.3.1 (SECURITY HARDENED)

PROJECT OVERVIEW
Mobile-friendly vanilla HTML/CSS/JS portal for Kedirectory's marketing team ("Employee Portal") to create directory hubs, create unclaimed business pages (via Hybrid Brain Matcher), edit unclaimed pages they created, track follow-up notes, receive claim/payment/renewal/failure notifications, share 1-tap WhatsApp owner claim pitches, and trigger debounced site builds.
- Connects to Firebase project: `directory-engine-7a41f`
- Shared Ecosystem URLs:
  - Public Engine (Astro SSG): `https://kedirectory.co.ke`
  - Owner Dashboard: `https://owners.kedirectory.co.ke`
  - Admin Dashboard: `https://admin-dashboard-dc821.web.app`
  - Employee Portal Staging Hosting URL: `https://workers-kedirectory.web.app`
  - Planned Live Custom Subdomain (Phase 4E): `https://employee.kedirectory.co.ke`

CRITICAL BRANDING & ARCHITECTURE RULE (UI vs BACKEND)
- **Visual UI Branding:** All human-facing text uses **"Employee"** (`Employee Portal`, `Employee Sign In`, `Employee Dashboard`, `Employee accounts are provisioned by Kedirectory Admin`), never "Worker".
- **Backend & Database Compatibility (100% Untouched):** All backend Cloud Functions (`worker*`), Firestore collections (`workers`, `workerNotes`, `workerNotifications`, `workerRateLimits`), custom claim (`worker: true`), and `directories.workerUids` / `createdByWorkerUid` remain unchanged so zero backend edits or data migrations are needed.

TECH STACK & HOSTING CONFIGURATION
- Frontend: Single-page vanilla HTML/CSS/JS + Firebase JS SDK **v9.23.0 compat** (`firebase-app-compat.js`, `firebase-auth-compat.js`, `firebase-firestore-compat.js`, `firebase-functions-compat.js`)
- Firebase Project Config (`directory-engine-7a41f`):
  - `apiKey`: `AIzaSyAhCSuSWNX3cgBf8RCzpXr8zvf6IGrJIho`
  - `authDomain`: `directory-engine-7a41f.firebaseapp.com`
  - `projectId`: `directory-engine-7a41f`
  - `storageBucket`: `directory-engine-7a41f.firebasestorage.app`
  - `messagingSenderId`: `411515509449`
  - `appId`: `1:411515509449:web:d148091695d5830b760b18`
- Visual Design Tokens:
  - KE badge: `#0066cc` (`--blue`), hover `#0052a3`
  - Primary Navy: `#0f172a` (`--navy`)
  - Primary Accent / CTA: `#ea580c` (`--orange`), hover `#c2410c`
  - Page Background: `#f8fafc` (`--bg`), Card Background: `#ffffff`
  - Status Colors: Green `#16a34a` / `#f0fdf4`, Amber `#d97706` / `#fffbeb`, Red `#dc2626` / `#fef2f2`, Blue `#0066cc` / `#eff6ff`
  - Footer: `#0f172a` navy footer with Admin Helpline `0741 986 556` (WhatsApp `https://wa.me/254741986556` & Call `tel:+254741986556`)
- Hosting Site (`firebase.json`, `.firebaserc`, `robots.txt`):
  - `.firebaserc`: `projects.default = "directory-engine-7a41f"`
  - `robots.txt`: `User-agent: *` / `Disallow: /` (blocks search engine crawling of internal portal routes).
  - `firebase.json`: `"site": "workers-kedirectory"`, `"public": "."`, ignores `firebase.json`, `**/.*`, `**/node_modules/**`, `*.md`.
  - Security Headers (`**`):
    - `X-Content-Type-Options: nosniff`
    - `X-Frame-Options: DENY`
    - `Referrer-Policy: strict-origin-when-cross-origin`
    - `Permissions-Policy: camera=(), microphone=(), geolocation=()`
    - `Strict-Transport-Security: max-age=31536000; includeSubDomains`
    - `X-Robots-Tag: noindex, nofollow`
    - `Cross-Origin-Opener-Policy: same-origin`
    - `Content-Security-Policy`: `default-src 'self'; script-src 'self' 'unsafe-inline' https://www.gstatic.com; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob: https://storage.googleapis.com https://kedirectory-images.firebasestorage.app https://firebasestorage.googleapis.com; font-src 'self' data:; connect-src 'self' https://*.googleapis.com https://*.cloudfunctions.net https://*.firebaseio.com wss://*.firebaseio.com; frame-src 'self' https://directory-engine-7a41f.firebaseapp.com; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; upgrade-insecure-requests`
  - Cache Headers (`**/*.@(js|css)` and `**/*.html`): `Cache-Control: no-cache, no-store, must-revalidate`.

SECURITY, ROLE GATE & BLOCKED FIELDS
1. **Authentication & Real-Time Instant Revocation Gate (`index.html`, `dashboard.html`, `create-page.html`, `edit-page.html`, `how-it-works.html`):**
   - Verifies BOTH `user.getIdTokenResult(true).claims.worker === true` AND `db.collection('workers').doc(user.uid).get()` exists with `active === true`.
   - All 4 authenticated pages attach a live Firestore `onSnapshot` watcher (`workerUnsub` on `workers/{uid}`) so Admin deactivation signs out and kicks out even an already-open tab in under 1 second (`?reason=deactivated`).
   - Supports `?reason=deactivated` and `?reason=unauthorized` redirects back to `index.html`.
   - Includes inline Forgot Password (`auth.sendPasswordResetEmail`). No self-signup exists.
   - All dynamic text rendered via `escapeHtml()`, all external links/images validated via `safeHttpUrl()` (`^https?://`), and all Website/Social URL inputs validated client-side via `isValidOptionalHttpUrl()` (`http:`/`https:` only) in `create-page.html` and `edit-page.html`.
2. **Zero Direct Client Writes:**
   - All creates, edits, image uploads, notes, notification reads, and publish triggers go exclusively through Cloud Functions (`functions/worker.js`, `functions/self-creation.js`, `functions/utils-geo.js`, `functions/ai-bundles.js`). Read-only `nicheFields`, `directories`, and `businesses` lookups are used solely for category autocomplete and loading existing unclaimed page data into `edit-page.html`.
3. **Strictly Blocked Fields (NEVER render or send):**
   - Bookings (`bookings*`), multi-photo `gallery`, `ownerStory`, Wallets, Payments, `annualPriceKES`, `directoryPosition`, approvals, deletes.

IMPLEMENTED PAGES & FEATURES
1. **`index.html` (Phase 4A):**
   - Employee Sign-In + Forgot Password inline toggle + Show/Hide password toggle + dual `worker:true` claim & `workers/{uid}.active === true` verification.
2. **`dashboard.html` (Phase 4B + Hardened):**
   - Sticky topbar with KE branding, `Employee Portal` pill, nav (`Dashboard`, `+ Create Page`, `How It Works`), Notification Bell with unread badge, employee display name (`workers/{uid}.name`), and `Sign Out`.
   - Real-time `onSnapshot` revocation watcher on `workers/{uid}`.
   - Pipeline powered by `workerGetMyPipeline`:
     - 6 interactive clickable stats cards (`Created`, `Unclaimed`, `Claimed`, `Live on Site`, `Paid`, `Renewal Due`) that also filter the list.
     - Displays `lastDeployedAt` build timestamp.
     - Live search input (matches `name`, `nicheDisplay`, `locationDisplay`, `phoneDisplay`, `slug`) + status filter pills (`All`, `Unclaimed`, `Claimed`, `Live`, `Pending Build`, `Paid`, `Renewal Due`).
     - Per-page cards showing cover thumbnail (or initials fallback), placement badge (`Directory Listing` / `Standalone Page`), standing badge (`Unclaimed` / `Claimed • 14-Day Trial` / `Claimed • Paid` / `Renewal Due`), build status badge (`Live on Site` / `Pending Build`).
     - Actions per card:
       - `View ↗` (`item.url`)
       - 1-tap `💬 WhatsApp Pitch` (for unclaimed pages: normalizes Kenyan phone to `254...` and pre-fills `item.url` + `item.claimUrl` to `owners.kedirectory.co.ke/claim.html?dir=...&id=...`; for `renewal_due` pages: pre-fills renewal follow-up message)
       - `Copy Claim Link` (copies `item.claimUrl` to clipboard)
       - `✏️ Edit` (only when `item.canEdit === true`, links to `edit-page.html?dir=...&id=...`; replaced with `🔒 Owner Managed` once claimed)
       - `📝 Notes` (opens Follow-up Notes modal)
   - Follow-up Notes Modal: loads via `workerListNotes({ targetId })`, saves via `workerAddNote({ targetType, directoryId, targetId, note })` (`maxlength="1000"`).
   - Notification Bell & Slide-Over Drawer: loads via `workerListNotifications()`, marks individual (`notificationId`) or all (`markAll: true`) read via `workerMarkNotificationRead()`. Displays `page_claimed`, `page_paid`, `renewal_due`, `page_creation_failed` (`errorDetail`).
   - Debounced `🚀 Publish Now` button calling `workerTriggerPublish()` and showing `queuedAlready` / ETA feedback banner.
3. **`create-page.html` (Phase 4C + Hardened):**
   - Real-time `onSnapshot` revocation watcher on `workers/{uid}`.
   - Two creation modes via top tabs:
     - **Mode A (`+ Create Business Page` -> `workerCreateBusinessPage`):**
       - **Smart Auto-Fill (`extractBusinessDetails`):** Accepts website URL, Google Maps link, or pasted About/Bio text (`url` vs `rawText` auto-detected, passes `nicheFields` for context); handles `blockedBySite` gracefully; fills `name`, `location` + `county`, `phone`, `whatsapp`, `email`, `website`, `hours`, `directions`, `summary`, `socialLinks`, `coordinates`, `nicheGuess` (auto-loads niche), and `nicheSpecific`.
       - **Live Duplicate Detector (`checkBusinessDuplicate`):** Runs on blur of Name, Phone, or Town; displays existing matches with `View Existing ↗` and unclaimed `Owner Claim Link ↗` (`?dir=__business__&id=...` or `?dir={dirId}&id={listingId}`).
       - **Niche Resolver & Dynamic Fields (`workerResolveNiche`):** Free-text category input with `nicheFields` `<datalist>` autocomplete; loads on field change or explicit `Load Niche Fields` button (prevents partial-keystroke AI calls); dynamically renders `text`, `number`, `dropdown`, and `checkbox-group` inputs for `nicheSpecific`.
       - **Kenya Town → 47 County Auto-Fill:** Embeds `TOWN_COUNTY` (~200 Kenyan towns/estates from `functions/utils-geo.js`, enforcing `Hindi → Lamu County`) and `<select>` of all 47 official Kenyan counties.
       - **Google Maps Pin Extractor + 30s Guide:** Local regex parser (`parseMapsLocal`) extracts `!3d!4d`, `@lat,lng`, `?q=`, and `/place/Name` at $0 Cloud Function cost before falling back to `resolveMapLink({ url })` for short links (`maps.app.goo.gl`, etc.), displaying `outsideKenyaWarning` if outside Kenya bounds.
       - **Single Cover Photo (`workerUploadPhoto`):** 8 MB cap, uploads as `photoRole: 'cover'`, receives 1400px WebP URL + Vision AI auto-generated `altText` (auto-filled into the alt text box immediately after upload).
       - **Pre-Submit Completeness & URL Gate:** Blocks submission before any Cloud Function/AI call if any required field is missing/invalid (`bizName` >= 2, `isValidKenyaPhone`, `bizTown` >= 2, `bizCounty`, `bizNiche` >= 2, optional email format, optional `http:`/`https:` check on Website/Facebook/Instagram/X, `bizHours`, `bizDirections` >= 15, `bizSummary` >= 30); highlights invalid fields in red (`.field-invalid`), displays bulleted error list, scrolls/focuses first missing field, and prompts confirmation if Cover Photo or Google Maps Coordinates are missing.
       - **Success Card:** Shows placement (`existing_directory` vs `standalone`), live URL, Owner Claim Link, 1-tap `💬 WhatsApp Claim Pitch`, `Copy Claim Link`, and `🚀 Publish Site Now`.
     - **Mode B (`+ Create Directory Hub` -> `workerCreateDirectory`):**
       - Niche (`nicheName` + dynamic fields loader), optional `categoryTag`, `location` + auto-filled `county`, optional `subCounty`, live URL slug preview (`{nicheSlug}[-{categoryTag}]-{locationSlug}`), optional `locationDescription` (AI 2-in-1 generates if blank), single Hero Photo (`photoRole: 'hero'`, auto-generates AI alt text on upload), and toggled-ON recommended `firstListing` fields (with duplicate check, Maps extractor, dynamic `nicheSpecific`, cover photo, and strict Pre-Submit Completeness & URL Gate on all required directory & 1st listing fields).
4. **`edit-page.html` (Phase 4D + Hardened):**
   - Real-time `onSnapshot` revocation watcher on `workers/{uid}`.
   - Loads existing unclaimed page via `?dir={directoryId}&id={targetId}` (supports both `directories` listings and `__business__` standalone docs).
   - **Ownership & Claim Lock Guard:** Blocks editing with `🔒 Page Claimed & Owner Managed` or `Access Restricted` screen if `ownerUid || verified === true || createdByWorkerUid !== uid` (and handles server `permission-denied` gracefully).
   - **Smart-Diff AI Counter (`workerAiUpdateCount` / 3 max):** Shows `AI Refreshes Used: X / 3` pill (`MAX_AI_REGENS = 3`). Contact/pin/photo edits save at 0 AI refreshes; text edits (`name`, `summary`, `directions`, `hours`, `nicheSpecific`) trigger AI refresh via `workerUpdatePage` up to 3 times per page.
   - Allows editing `name`, `phone`, `whatsapp`, `email`, `website`, `socialLinks`, `nicheSpecific`, Maps Pin Extractor (`coordinates`), `hours`, `directions`, `summary`, and single Cover Photo (`workerUploadPhoto`) with completeness & `http:`/`https:` URL validation and quick `🚀 Publish Site Now`. Town, County, Category, and URL Slug remain fixed.
5. **`how-it-works.html` (Phase 4D + Hardened):**
   - Real-time `onSnapshot` revocation watcher on `workers/{uid}`.
   - Employee Playbook covering the 4-step workflow, E-E-A-T Completeness Checklist, 30-second Google Maps Pin Guide, Smart Placement & 3-regen Editing rules, copyable WhatsApp Owner Claim Pitch template, and direct Admin Helpline (`0741 986 556`).

LIVE BACKEND CALLABLE CONTRACTS (VERIFIED 100%)
From `functions/worker.js`:
- `workerResolveNiche({ nicheName | nicheSlug })` -> `{ success, isNew, matchType, nicheSlug, nicheName, fields, warnings? }`
- `workerUploadPhoto({ imageBase64, businessName, niche, photoRole: 'cover'|'hero' })` -> `{ success, url, altText }` (max 8 MB, resized to 1400px WebP in `kedirectory-images`, 25/hr cap)
- `workerCreateBusinessPage({ name, nicheName, nicheSlug, location, county, phone, whatsapp, email, website, summary, directions, hours, coordinates, socialLinks, nicheSpecific, thumbnail, thumbnailAlt })` -> `{ success, placement: 'existing_directory'|'standalone', targetType, directoryId, targetId, slug, url, fullUrl, claimUrl }` (60s cooldown, 25/day cap; Hindi = Lamu County; min lengths: name >= 2, summary >= 30, directions >= 15, hours required)
- `workerCreateDirectory({ nicheName, location, county, subCounty, categoryTag, heroImage, heroImageAlt, locationDescription, firstListing? })` -> `{ success, directoryId, url, fullUrl, firstListing }`
- `workerUpdatePage({ directoryId, targetId, updates })` -> `{ success, aiRegenerated }` (only unclaimed `ownerUid == null && verified !== true` pages created by caller; smart-diff AI capped at 3 regens via `workerAiUpdateCount`)
- `workerGetMyPipeline()` -> `{ success, counters: { created, unclaimed, claimed, live, paid, renewalDue }, items: [{ targetType, directoryId, targetId, slug, name, nicheSlug, nicheDisplay, locationDisplay, phoneDisplay, whatsapp, thumbnail, url, claimUrl, claimed, paid, standingStatus, liveOnSite, canEdit, createdAt, lastEditedAt }], lastDeployedAt }`
- `workerTriggerPublish()` -> `{ success, queuedAlready, message }` (15-min per-worker & global debounce)
- `workerAddNote({ targetType: 'directory'|'listing'|'business', directoryId, targetId, note })` -> `{ success, noteId, createdAt }` (note <= 1000 chars)
- `workerListNotes({ targetId? })` -> `{ success, notes }`
- `workerListNotifications()` -> `{ success, notifications, unreadCount }` (types: `page_claimed`, `page_paid`, `renewal_due`, `page_creation_failed`)
- `workerMarkNotificationRead({ notificationId?, markAll? })` -> `{ success, updated? }`
From `functions/self-creation.js`, `functions/utils-geo.js`, `functions/ai-bundles.js`:
- `checkBusinessDuplicate({ name, phone, location })` -> `{ hasDuplicate, matches: [{ sourceType, directoryId, listingId, businessId, claimDirectoryId, claimListingId, name, location, nicheDisplay, phoneDisplay, url, isClaimed, matchReason }] }`
- `resolveMapLink({ url })` -> `{ success, lat, lng, suggestedName, resolvedUrl, outsideKenyaWarning }` (30/10m)
- `extractBusinessDetails({ url, rawText, nicheFields })` -> `{ success, sourceType, blockedBySite, message, outsideKenyaWarning?, extracted: { name, nicheGuess, location, county, phone, whatsapp, email, website, hours, directions, summary, socialLinks, nicheSpecific, coordinates } }` (30/hr)

FILE INVENTORY (HARDENED)
C:\Users\stevehungi\Desktop\worker-dashboard\
├── .firebaserc — Firebase default project `directory-engine-7a41f`
├── .gitignore — Ignores `.firebase/`, `firebase-debug*.log`, `.DS_Store`, `*.backup`
├── robots.txt — Blocks all crawlers (`Disallow: /`)
├── firebase.json — Hosting config for `workers-kedirectory` with strict CSP, `X-Robots-Tag`, COOP, security & no-cache headers
├── index.html — Employee Sign-In + Forgot Password + dual `worker:true` claim & `workers/{uid}.active === true` session gate
├── dashboard.html — Employee Pipeline, WhatsApp Claim Pitch, Notes Modal, Notification Drawer, Publish Now & live `onSnapshot` revocation watcher
├── create-page.html — Create Business Page (Mode A) + Create Directory Hub (Mode B) with Completeness/URL Gate & live `onSnapshot` revocation watcher
├── edit-page.html — Edit Unclaimed Pages + Claim-Lock Protection + 3-Regen AI Counter + URL Gate & live `onSnapshot` revocation watcher
├── how-it-works.html — Employee Playbook, E-E-A-T Checklist, 30s Maps Guide, WhatsApp Pitch Script & live `onSnapshot` revocation watcher
└── WORKER-KNOWLEDGE.md — This file (V1.3.1)

PENDING PHASE
- Phase 4E: Connect live custom subdomain `employee.kedirectory.co.ke` + Google Cloud API Key referrer lock + Cloudflare WAF/HTTPS + end-to-end verification

CONTACT
Admin WhatsApp / Helpline: 0741 986 556
Email: stevemacharia356@gmail.com