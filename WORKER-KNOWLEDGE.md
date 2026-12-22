# WORKER-KNOWLEDGE.md — KEDIRECTORY EMPLOYEE PORTAL V1.7 (PHASE 5E + BEGINNER TRAINING PLAYBOOK)

================================================================================
1. PROJECT OVERVIEW & ECOSYSTEM INTEGRATION
================================================================================
Mobile-friendly, responsive vanilla HTML/CSS/JS portal built for Kedirectory's marketing team ("Employee Portal") to:
1. Create new category + town Directory Hubs on Kedirectory (mirroring Admin directory creation).
2. Create unclaimed business listings via the Hybrid Brain Matcher (auto-routing into existing published directories or creating standalone local pages).
3. Use SSRF-safe URL/Text Smart Auto-Fill to extract facts from business websites, social text, and Google Maps links.
4. Upload single cover/hero photos (WebP 1400px with AI-generated alt text in `kedirectory-images`).
5. Extract Google Maps coordinates at $0 cost via local regex and the `resolveMapLink` callable.
6. Edit unclaimed worker-created pages with smart-diff AI capped at 3 regenerations (contact/pin/photo edits cost 0 AI regens).
7. Manage follow-up notes on businesses (`workerNotes`).
8. Receive real-time alerts on page claims, subscription payments, upcoming renewals, and creation failures (`workerNotifications`).
9. Generate 1-tap WhatsApp owner claim pitches pre-filled with live preview URLs, direct Owner Claim links, and real page view/click traction when available.
10. Trigger debounced manual site builds (dispatches to GitHub Actions Astro SSG).
11. Monitor personal Work Health (Claim Rate %, Paid Rate %, E-E-A-T Quality Score, daily/weekly pace) and live page performance (views, calls, WhatsApp, maps, book clicks, AI chats, leads) both pre-claim and post-claim via `workerGetAnalytics`.
12. Train zero-experience new employees step-by-step via the interactive beginner Playbook & end-to-end sandbox walkthrough (`how-it-works.html`).

FIREBASE PROJECT & LIVE ECOSYSTEM URLS:
- Firebase Project: `directory-engine-7a41f`
- 1. Public Engine (Astro SSG): `https://kedirectory.co.ke`
     Folder: `C:\Users\stevehungi\Desktop\directory-engine`
     Knowledge: `C:\Users\stevehungi\Desktop\directory-engine\ENGINE-KNOWLEDGE.md` (V2.9.9)
- 2. Owner Dashboard: `https://owners.kedirectory.co.ke`
     Folder: `C:\Users\stevehungi\Desktop\owner-dashboard`
     Knowledge: `C:\Users\stevehungi\Desktop\owner-dashboard\OWNER-KNOWLEDGE.md` (V2.9)
- 3. Admin Dashboard & Backend: `https://admin-dashboard-dc821.web.app`
     Folder: `C:\Users\stevehungi\Desktop\directory-dashboard`
     Knowledge: `C:\Users\stevehungi\Desktop\directory-dashboard\DASHBOARD-KNOWLEDGE.md` (V5.1)
- 4. Employee Portal (This App):
     Live Custom Domain: `https://employee.kedirectory.co.ke`
     Firebase Hosting Site: `workers-kedirectory` (`https://workers-kedirectory.web.app`)
     Local Folder: `C:\Users\stevehungi\Desktop\worker-dashboard`
     GitHub Repo: `https://github.com/stevemacharia356-lgtm/worker-dashboard.git`
     Knowledge: `C:\Users\stevehungi\Desktop\worker-dashboard\WORKER-KNOWLEDGE.md` (This file — V1.7)

================================================================================
2. CRITICAL BRANDING & ARCHITECTURE RULE (UI vs BACKEND)
================================================================================
- VISUAL FRONTEND UI BRANDING:
  All human-facing text uses "Employee" (`Employee Portal`, `Employee Sign In`, `Employee Dashboard`, `Employee Playbook`, `Employee accounts are provisioned by Kedirectory Admin`), NEVER "Worker".
- BACKEND & DATABASE COMPATIBILITY (100% UNTOUCHED):
  All backend Cloud Functions (`worker*`), Firestore collections (`workers`, `workerNotes`, `workerNotifications`, `workerRateLimits`), custom claims (`worker: true`), and database linkage fields (`directories.workerUids`, `businesses.createdByWorkerUid`, `listings.createdByWorkerUid`, `workerSource: 'worker_app'`) remain completely untouched so zero backend code changes, migrations, or database restructuring were required.

================================================================================
3. TECH STACK & RUNTIME CONFIGURATION
================================================================================
- Frontend Runtime: Vanilla HTML5 / CSS3 / ES6+ JavaScript.
- SDK: Firebase JS SDK v9.23.0 compat:
  * `https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js`
  * `https://www.gstatic.com/firebasejs/9.23.0/firebase-auth-compat.js`
  * `https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js`
  * `https://www.gstatic.com/firebasejs/9.23.0/firebase-functions-compat.js`
- Firebase Project Config (`directory-engine-7a41f`):
  * `apiKey`: `AIzaSyAhCSuSWNX3cgBf8RCzpXr8zvf6IGrJIho`
  * `authDomain`: `directory-engine-7a41f.firebaseapp.com`
  * `projectId`: `directory-engine-7a41f`
  * `storageBucket`: `directory-engine-7a41f.firebasestorage.app`
  * `messagingSenderId`: `411515509449`
  * `appId`: `1:411515509449:web:d148091695d5830b760b18`
- Visual Design System:
  * Brand KE Badge: `#0066cc` (`--blue`), hover `#0052a3`
  * Primary Navy Background/Text: `#0f172a` (`--navy`), `#1e293b` (`--navy-light`)
  * Primary Accent / CTA Orange: `#ea580c` (`--orange`), hover `#c2410c`
  * Neutral Background: `#f8fafc` (`--bg`), Card Background: `#ffffff` (`--card`)
  * Borders: `#e2e8f0` (`--border`), Inputs: `#cbd5e1`
  * Status Pills:
    - Green: `#16a34a` / `#f0fdf4` / border `#bbf7d0`
    - Amber: `#d97706` / `#fffbeb` / border `#fde68a`
    - Red: `#dc2626` / `#fef2f2` / border `#fecaca`
    - Blue: `#0066cc` / `#eff6ff` / border `#bfdbfe`
  * Footer: `#0f172a` with Admin Helpline `0741 986 556` (WhatsApp `https://wa.me/254741986556` and Call `tel:+254741986556`).

================================================================================
4. HOSTING, DOMAIN & CLOUDFLARE SETUP
================================================================================
- Firebase Hosting Config (`firebase.json` & `.firebaserc`):
  * Project: `directory-engine-7a41f`
  * Site: `workers-kedirectory`
  * Public directory: `.`
  * Ignores: `firebase.json`, `**/.*`, `**/node_modules/**`, `*.md`
- Cloudflare DNS Setup:
  * Domain: `kedirectory.co.ke`
  * Type: `CNAME`
  * Name: `employee`
  * Target: `workers-kedirectory.web.app`
  * Proxy status: `DNS only` (grey cloud) during SSL verification & provisioning; Google Trust Services / Let's Encrypt provisions dedicated SSL.
- Firebase Auth Authorized Domains:
  * `employee.kedirectory.co.ke` explicitly added to Authentication &rarr; Settings &rarr; Authorized Domains.
- Crawler Blocking (`robots.txt`):
  * `User-agent: *`
  * `Disallow: /`
- Hardened HTTP Headers (`firebase.json`):
  * `X-Content-Type-Options: nosniff`
  * `X-Frame-Options: DENY`
  * `Referrer-Policy: strict-origin-when-cross-origin`
  * `Permissions-Policy: camera=(), microphone=(), geolocation=()`
  * `Strict-Transport-Security: max-age=31536000; includeSubDomains`
  * `X-Robots-Tag: noindex, nofollow`
  * `Cross-Origin-Opener-Policy: same-origin`
  * `Content-Security-Policy`: `default-src 'self'; script-src 'self' 'unsafe-inline' https://www.gstatic.com; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob: https://storage.googleapis.com https://kedirectory-images.firebasestorage.app https://firebasestorage.googleapis.com; font-src 'self' data:; connect-src 'self' https://*.googleapis.com https://*.cloudfunctions.net https://*.firebaseio.com wss://*.firebaseio.com; frame-src 'self' https://directory-engine-7a41f.firebaseapp.com; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; upgrade-insecure-requests`
  * Cache-Control on `**/*.@(js|css)` and `**/*.html`: `no-cache, no-store, must-revalidate`

================================================================================
5. SECURITY ARCHITECTURE, GATES & RATE LIMITS
================================================================================
1. AUTHENTICATION & INSTANT REVOCATION GATE:
   - Initial Gate: On every page, checks `user.getIdTokenResult(true).claims.worker === true` AND verifies `db.collection('workers').doc(user.uid).get()` exists with `active === true`.
   - Real-Time Open-Tab Revocation Watcher: Every authenticated page (`dashboard.html`, `create-page.html`, `edit-page.html`, `how-it-works.html`) attaches a live Firestore `onSnapshot` listener (`workerUnsub`) to `workers/{user.uid}`. If an Admin deactivates the employee from the Admin Dashboard, the listener triggers in < 1 second, terminates the session via `auth.signOut()`, and redirects to `index.html?reason=deactivated`.
   - Admin account deactivation (`adminSetWorkerActive(false)`) strips the `worker` custom claim and calls `admin.auth().revokeRefreshTokens(uid)` on the backend.
   - Clean Sign Out: `signOutBtn` unsubscribes the listener before calling `auth.signOut()`.
   - Inline Forgot Password: `auth.sendPasswordResetEmail(email)` on `index.html`. No public self-signup exists.

2. ZERO DIRECT CLIENT WRITES:
   - Firestore security rules strictly block all direct client writes from workers to:
     * `directories` (`allow write: if isAdmin();`)
     * `businesses` (`allow write: if isAdmin();`)
     * `nicheFields` (`allow write: if isAdmin();`)
     * `workers` (`write: if false;`)
     * `workerNotes` (`write: if false;`)
     * `workerNotifications` (`write: if false;`)
     * `workerRateLimits` (`read, write: if false;`)
     * `analyticsTotals` (`read, write: if false;`)
     * `analyticsDaily` (`read, write: if false;`)
     * `system/*` (`write: if false;`)
   - Storage security rules strictly block all direct client uploads (`allow write: if isAdmin();`).
   - ALL writes go exclusively through Cloud Functions in `functions/worker.js`, `functions/self-creation.js`, `functions/utils-geo.js`, and `functions/ai-bundles.js`. Analytics reads go strictly through `workerGetAnalytics` in `functions/analytics.js`.

3. STRICTLY BLOCKED FIELDS (NEVER RENDERED OR SENT):
   - Bookings: `bookingsEnabled`, `bookingItems`, `bookingPageIntro`, `bookingPaymentConfig`, `bookingRulesConfig`
   - Gallery: Multi-photo `gallery` array (workers can only upload 1 single cover photo)
   - Owner Story: `ownerStory`, `ownerStoryRaw`, `ownerStoryCleanedAt`
   - Wallets & Payments: `wallets`, `walletTransactions`, `paymentRequests`, `walletTopUpRequests`
   - Monetization & Ranking: `annualPriceKES`, `directoryPosition`
   - Ownership: `ownerUid`, `ownerEmail`, `coOwnerUids`, `verified`
   - Status & Routing: `status`, `slug`, `routeDirectory`, `routeType`, `actionsLocked`, `actionsUnlockedUntil`, `trialStartedAt`, `trialEndsAt`, `aiUpdateCount`
   - Operations: Direct approvals, deletes, and locks.

4. BACKEND RATE LIMITS & COOLDOWNS (HARDENED):
   - Page Creation Cooldown: `WORKER_CREATE_COOLDOWN_MS = 60 * 1000` (60 seconds between creates).
   - Daily Page Limit: `WORKER_MAX_CREATES_PER_DAY = 25` (max 25 pages per 24 hours per worker).
   - Daily New Niche Limit: `WORKER_MAX_NEW_NICHES_PER_DAY = 12` (max 12 auto-generated niches per 24 hours per worker).
   - Photo Upload Limit: 25 uploads per hour per worker, max 8 MB file size, resized to 1400px WebP via `sharp`.
   - Smart Auto-Fill Limit: 30 calls per hour (`extractBusinessDetails`).
   - Google Maps Resolver Limit: 30 calls per 10 minutes (`resolveMapLink`).
   - Publish Debounce: `WORKER_PUBLISH_COOLDOWN_MS = 15 * 60 * 1000` (15-minute cooldown per-worker AND globally).
   - AI Regenerations Cap: `MAX_WORKER_AI_REGENS_PER_PAGE = 3` (smart-diff AI allows max 3 text regenerations per page; contact/pin/photo edits use 0 AI calls).

================================================================================
6. COMPLETE BACKEND CALLABLE CONTRACTS (FUNCTIONS/WORKER.JS, ANALYTICS.JS & SHARED)
================================================================================
1. `workerResolveNiche({ nicheName | nicheSlug })`
   - Input: `{ nicheName: string }`
   - Output: `{ success: true, isNew: boolean, matchType: string, nicheSlug: string, nicheName: string, fields: Array<{ fieldName, nicheSpecificKey, label, inputType, required, options }>, warnings?: array }`
   - Behavior: Uses `nicheEngine.findMatchingNiche` ($0 AI cost for existing niches) or safely generates, validates (`validateNicheArtifacts`), and caches a new niche document.

2. `workerUploadPhoto({ imageBase64, businessName, niche, photoRole: 'cover'|'hero' })`
   - Input: `{ imageBase64: string, businessName: string, niche: string, photoRole: 'cover'|'hero' }`
   - Output: `{ success: true, url: string, altText: string }`
   - Behavior: Re-encodes image buffer via `sharp` to 1400px WebP (quality 85), saves to dedicated bucket `kedirectory-images.firebasestorage.app` under `owners/worker-uploads/{uid}/{role}-{timestamp}.webp`, sets public read, and calls AI vision to generate descriptive SEO alt text.

3. `workerCreateBusinessPage(payload)`
   - Input: `{ name, nicheName, nicheSlug, location, county, phone, whatsapp, email, website, summary, directions, hours, coordinates: { lat, lng }?, socialLinks: { facebook, instagram, twitter }?, nicheSpecific: {}?, thumbnail, thumbnailAlt }`
   - Output: `{ success: true, placement: 'existing_directory'|'standalone', targetType: 'listing'|'business', directoryId, targetId, slug, url, fullUrl, claimUrl }`
   - Behavior:
     * Enforces rate limits (60s cooldown, 25/day).
     * Checks duplicates across directories, businesses, and pending submissions.
     * Enforces Hindi = Lamu County.
     * Ensures niche exists safely via `nicheEngine.ensureNicheSafe`.
     * Runs Brain Matcher against existing published directories.
     * Runs 3-in-1 `generateListingContentBundle` IN MEMORY FIRST. On AI failure, writes zero half-baked records and logs notifications.
     * On match: inserts listing into `directories/{dirId}.listings` via Firestore transaction, appends worker UID to `workerUids`, sets `annualPriceKES: 2000` (`DEFAULT_ANNUAL_PRICE_KES`, Admin-overridable), `verified: false`, `ownerUid: null`.
     * On standalone: writes `businesses/{routeDirectory}__{slug}` with `routeType: 'niche_location'`, `status: 'published'`, `annualPriceKES: 2000` (`DEFAULT_ANNUAL_PRICE_KES`, Admin-overridable), `verified: false`, `ownerUid: null`.
     * Alerts Admin (`worker_created_page` + `directory_opportunity` when 3+ standalone pages accumulate) and sets `system/build_status.dirty = true`.

4. `workerCreateDirectory(payload)`
   - Input: `{ nicheName, location, county, subCounty, categoryTag, heroImage, heroImageAlt, locationDescription, firstListing?: BusinessPayload }`
   - Output: `{ success: true, directoryId, url, fullUrl, firstListing: { listingId, url, claimUrl }? }`
   - Behavior:
     * Generates slug: `[nicheSlug, categoryTag?, locationSlug].filter(Boolean).join('-')`.
     * Checks for duplicate directory upfront.
     * Runs 2-in-1 `generateDirectoryContentBundle` (+ optional 1st listing 3-in-1 bundle) in memory.
     * Creates published `directories/{dirSlug}` doc with `workerUids: [uid]` (optional `firstListing` sets `annualPriceKES: 2000`, Admin-overridable).
     * Marks build dirty and alerts Admin.

5. `workerUpdatePage({ directoryId, targetId, updates })`
   - Input: `{ directoryId: string ('__business__' or directory ID), targetId: string, updates: Object }`
   - Output: `{ success: true, aiRegenerated: boolean }`
   - Behavior:
     * Enforces ownership gate: only allowed when `ownerUid == null && verified !== true && createdByWorkerUid === uid`.
     * Smart-diff check: contact/coordinates/social/photo updates run at 0 AI cost.
     * Substantive text changes (`name`, `summary`, `directions`, `hours`, `nicheSpecific`) re-run the 3-in-1 bundle, capped at 3 times via `workerAiUpdateCount`.

6. `workerGetMyPipeline()`
   - Input: `{}`
   - Output: `{ success: true, counters: { created, unclaimed, claimed, live, paid, renewalDue }, items: Array<{ targetType, directoryId, targetId, slug, name, nicheSlug, nicheDisplay, locationDisplay, phoneDisplay, whatsapp, thumbnail, url, claimUrl, claimed, paid, standingStatus, liveOnSite, canEdit, createdAt, lastEditedAt }>, lastDeployedAt }`
   - Behavior: Performs indexed Firestore queries (`directories.workerUids array-contains uid` and `businesses.createdByWorkerUid == uid`). Derives `liveOnSite` by comparing against `system/build_status.lastDeployedAt`. Derives `standingStatus` (`unclaimed | trial | paid | renewal_due`) with zero financial/owner leaks.

7. `workerTriggerPublish()`
   - Input: `{}`
   - Output: `{ success: true, queuedAlready: boolean, message: string }`
   - Behavior: Enforces 15-minute cooldown per-worker and globally via `system/build_status.lastManualDispatchAtMs`. Dispatches repository dispatch (`manual-deploy`) to GitHub Actions for `stevemacharia356-lgtm/directory-engine`.

8. `workerAddNote({ targetType, directoryId, targetId, note })`
   - Input: `{ targetType: 'directory'|'listing'|'business', directoryId: string, targetId: string, note: string (max 1000) }`
   - Output: `{ success: true, noteId: string, createdAt: string }`
   - Behavior: Appends follow-up note into `workerNotes/{noteId}` with worker UID.

9. `workerListNotes({ targetId? })`
   - Input: `{ targetId?: string }`
   - Output: `{ success: true, notes: Array<{ id, workerUid, targetType, directoryId, targetId, note, createdAt }> }`
   - Behavior: Reads worker's own notes from `workerNotes` ordered by `createdAt desc`.

10. `workerListNotifications()`
    - Input: `{}`
    - Output: `{ success: true, notifications: Array<{ id, workerUid, type, targetType, directoryId, targetId, targetName, message, errorDetail, read, createdAt }>, unreadCount: number }`
    - Behavior: Reads last 40 alerts from `workerNotifications` for the worker (`page_claimed`, `page_paid`, `renewal_due`, `page_creation_failed`).

11. `workerMarkNotificationRead({ notificationId?, markAll?: boolean })`
    - Input: `{ notificationId?: string, markAll?: boolean }`
    - Output: `{ success: true, updated?: number }`
    - Behavior: Marks one notification or all unread worker notifications as read.

12. `workerGetAnalytics({ days? })` (V1.6 — Phase 5E, in `functions/analytics.js`)
    - Input: `{ days?: number (7..90, default 30) }`
    - Output: `{ success: true, days, generatedAt, summary: { totalCreated, liveOnSite, pendingBuild, unclaimedCount, claimedCount, paidCount, renewalDueCount, claimRatePct, paidRatePct, avgQualityScore, createdToday, createdLast7d, createdLast30d, dailyCap, totalViewsPeriod, totalLeadsPeriod, totalCallsPeriod, totalWhatsappPeriod, totalMapsPeriod, totalBookClicksPeriod, totalChatOpensPeriod, totalBookingsPeriod, totalViewsAllTime, totalLeadsAllTime, claimedViewsAllTime, claimedLeadsAllTime, unclaimedViewsAllTime, unclaimedLeadsAllTime, bestPageName, bestPageViews }, dailySeries: Array<{ date, views, leads, callClicks, whatsappClicks, mapClicks }>, pages: Array<{ entityKey, targetType, directoryId, targetId, name, nicheDisplay, locationDisplay, url, claimUrl, phoneDisplay, whatsapp, claimed, paid, standingStatus, daysRemaining, liveOnSite, qualityScore, qualityGrade, qualityTips, period, allTime, createdAt }> }`
    - Behavior: Queries `directories` (`workerUids array-contains uid`) and `businesses` (`createdByWorkerUid == uid`), fetches `analyticsTotals` + `analyticsDaily` by `entityKey` so employees see full views and leads **both before and after an owner claims & pays**, computes E-E-A-T quality scores (`0–100`), and strips all sensitive owner email/financial fields.

SHARED CALLABLES:
- `checkBusinessDuplicate({ name, phone, location })`: Checks directories, businesses, and pending submissions. Returns `hasDuplicate: boolean` and `matches[]` with `claimDirectoryId` and `claimListingId`.
- `resolveMapLink({ url })`: Follows Google Maps redirects up to 5 hops, parses pins, viewport center, query params, place names, and validates against Kenya boundary coordinates.
- `extractBusinessDetails({ url?, rawText?, nicheFields? })`: SSRF-safe scraper and AI auto-filler. Parses websites, JSON-LD, meta tags, and pasted social text; returns extracted business facts.

================================================================================
7. FRONTEND PAGE INVENTORY & IMPLEMENTATION DETAILS
================================================================================
All pages are located in `C:\Users\stevehungi\Desktop\worker-dashboard\`:

1. `index.html` (Employee Sign-In & Password Reset):
   - Clean card layout with KE brand badge and "Employee Portal" pill.
   - Dual authentication check: `getIdTokenResult().claims.worker === true` AND `workers/{uid}.active === true`.
   - Immediate sign-out and alert if account is inactive or not an employee.
   - Handles URL params `?reason=deactivated` and `?reason=unauthorized`.
   - Password visibility toggle (Show/Hide).
   - Inline "Forgot password?" toggle calling Firebase `sendPasswordResetEmail`.
   - Admin helpline contact in footer: `0741 986 556`.

2. `dashboard.html` (Employee Pipeline, Work Health & Page Performance Dashboard — V1.6):
   - Sticky topbar with navigation (`Dashboard`, `+ Create Page`, `How It Works`), unread notification bell badge, employee name, and sign out button.
   - Real-time `onSnapshot` revocation watcher on `workers/{uid}`.
   - Hero bar with last build deployed timestamp and `🚀 Publish Now` button.
   - **Two View Tabs (`📋 My Pipeline` | `📊 Work Health & Page Performance`):**
     * **Tab 1 — `📋 My Pipeline`:**
       - 6 Interactive Pipeline Stat Cards (clicking any card filters the list): `Created`, `Unclaimed`, `Claimed`, `Live on Site`, `Paid`, `Renewal Due`.
       - Filter Toolbar: Real-time search input (matches name, niche, town, phone, slug) and filter pills (`All`, `Unclaimed`, `Claimed`, `Live`, `Pending Build`, `Paid`, `Renewal Due`).
       - Business Cards: Displays thumbnail (or initials fallback), title, niche, town, phone, standing badge (with trial `daysRemaining` when claimed), live status badge, placement type badge, plus live **Views / Leads / Quality Score** badges populated from `workerGetAnalytics` for **both unclaimed and claimed/paid pages**.
       - Card Actions:
         * `View ↗`: Opens live page on `https://kedirectory.co.ke`.
         * `💬 WhatsApp Pitch`: Pre-fills personalized WhatsApp pitch to owner's phone with live page link, direct claim link (`https://owners.kedirectory.co.ke/claim.html?dir=...&id=...`), and real view/click traction when `allViews > 0` (or renewal follow-up with total views when `renewal_due`).
         * `Copy Claim Link`: Copies direct claim URL to clipboard.
         * `✏️ Edit`: Opens `edit-page.html` (active only while unclaimed; replaced with `🔒 Owner Managed` once claimed).
         * `📝 Notes`: Opens Follow-up Notes modal.
     * **Tab 2 — `📊 Work Health & Page Performance` (`workerGetAnalytics`, V1.6 — Phase 5E):**
       - 7d / 30d / 90d range selector + Refresh button (CSP-safe event delegation).
       - 4 KPI cards: `Claim & Paid Conversion` (`claimRatePct`, `paidRatePct`), `Avg Page Quality` (`0–100` E-E-A-T score + live vs pending counts), `Creation Pace` (`today / 25 cap`, `last 7d`, `last 30d`), and `Views & Leads`.
       - Inline SVG Daily Traffic & Leads chart with interactive tap/hover day tooltips.
       - Lead Actions bar breakdown (`Phone Call Clicks`, `WhatsApp Clicks`, `Google Maps Pins`, `Book Now Clicks`, `AI Chat Opens`) + **Post-Claim Impact** (`Claimed Pages` vs `Unclaimed Pages` views/leads + `Top Performing Page`).
       - Filterable **All Created Pages Performance (Pre-Claim & Post-Claim)** list (`All`, `Claimed & Paid`, `Unclaimed`, `Quality < 80`) showing standing + days remaining, quality score, 8 performance metric chips (`Views (Xd)`, `All-Time Views`, `Calls`, `WhatsApp`, `Map Pins`, `Book Clicks`, `AI Chats`, `Leads`), and pre-claim quality fix tips with `✏️ Improve` links.
   - Follow-up Notes Modal: Threaded notes history via `workerListNotes` and new note submission via `workerAddNote`.
   - Notifications Slide-Over Drawer: Slide-out drawer displaying alerts, unread highlight pills, error details, mark single read, and "Mark all read" button.

3. `create-page.html` (Hybrid Business & Directory Creator):
   - Real-time `onSnapshot` revocation watcher on `workers/{uid}`.
   - Two top mode tabs:
     * Mode A: `+ Create Business Page` (Hybrid Brain Matcher auto-routes into directory or standalone page).
     * Mode B: `+ Create Directory Hub` (Launches new Directory Hub with recommended 1st listing).
   - Smart Auto-Fill Box: Accepts website URL, Google Maps link, or pasted text; extracts facts via `extractBusinessDetails` and auto-fills form fields.
   - Live Duplicate Detector: Triggers on blur of Name, Phone, or Town; displays duplicate alert banner with links to existing listings and claim URLs.
   - Dynamic Niche Resolver: Free-text niche input with autocomplete from `nicheFields` `<datalist>`; `Load Niche Fields` button calls `workerResolveNiche` and renders dynamic `nicheSpecific` inputs (text, number, dropdown, checkbox-group).
   - Town & County Auto-Fill: Embeds ~200 Kenyan town-to-county lookup (`TOWN_COUNTY`), enforcing Hindi = Lamu County, with dropdown of all 47 official Kenyan counties.
   - Google Maps Pin Extractor: Local regex parser (`parseMapsLocal`) runs at $0 cost; falls back to `resolveMapLink` callable for short links (`maps.app.goo.gl`). Includes 30-second mobile pin guide.
   - Single Cover Photo Upload: 8 MB limit; uploads via `workerUploadPhoto`; converts to 1400px WebP; auto-fills AI-generated alt text.
   - Pre-Submit Completeness & URL Gate: Blocks submission client-side if required fields are missing or invalid; highlights invalid fields in red (`.field-invalid`); verifies `isValidKenyaPhone` (`07xx`, `01xx`, `+254`); verifies `isValidOptionalHttpUrl` (`http:`/`https:`) on website and social links; verifies directions >= 15 chars and summary >= 30 chars; prompts confirmation if photo or map pin are missing.
   - Mode B Specifics: Category tag, live directory slug preview (`https://kedirectory.co.ke/{slug}/`), optional location intro, directory hero photo, and toggled-ON recommended first listing fields.
   - Success Banner: Displays live page URL, owner claim link, 1-tap WhatsApp pitch button, copy claim link button, and `🚀 Publish Site Now` button.

4. `edit-page.html` (Unclaimed Page Editor & Smart-Diff AI):
   - Real-time `onSnapshot` revocation watcher on `workers/{uid}`.
   - Reads URL parameters `?dir={directoryId}&id={targetId}`.
   - Ownership Lock Screen: If `ownerUid` exists or `verified === true`, or if `createdByWorkerUid !== uid`, displays `🔒 Page Claimed & Owner Managed` or `Access Restricted` screen and locks all editing.
   - Smart-Diff AI Counter: Displays `AI Refreshes Used: X / 3` pill. Explains that contact/pin/photo edits cost 0 AI calls, while substantive text edits refresh AI Summary, FAQs, and Review up to 3 times per page.
   - Form Fields: Allows editing Business Name, Phone, WhatsApp, Email, Website, Social Links, Map Pin, Operating Hours, Written Directions, Summary, dynamic Category Fields, and single Cover Photo.
   - Fixed Routing: Town, County, Niche, and URL Slug remain fixed to prevent breaking live URLs.
   - Pre-Submit Completeness & URL Gate: Enforces the same strict validation and URL format checks before saving.
   - Save & Publish: Saves via `workerUpdatePage` and provides instant `🚀 Publish Site Now` button.

5. `how-it-works.html` (Complete Beginner Training Playbook & End-to-End Practice Guide — V1.7):
   - Real-time `onSnapshot` revocation watcher on `workers/{uid}` + quick-nav jump bar (`#why-it-exists`, `#three-portals`, `#three-ais`, `#hands-on-test`, `#field-checklist`, `#maps-guide`, `#owner-pitch`).
   - **Section 1 (Why Kedirectory Exists):** Non-technical explanation contrasting WhatsApp Status / Facebook posts / costly custom websites with Kedirectory's permanent Google-searchable shop, 1-tap direct calls/WhatsApp, 24/7 AI assistant, and KES 2,000/year after 14-day free trial.
   - **Section 2 (The 3 Parts):** Visual explanation of `employee.kedirectory.co.ke`, `kedirectory.co.ke`, and `owners.kedirectory.co.ke`.
   - **Section 3 (The 3 AI Assistants & Category Details):** Explains Homepage AI (Kenya-wide, English/Swahili/Sheng), Directory AI (side-by-side comparison), and Business Page AI (24/7 personal salesperson with Call/WhatsApp/Book buttons) with real sample questions, plus strong guidance on ticking as many true Category (Niche) Details as possible.
   - **Section 4 (Interactive 6-Step Hands-On Practice Walkthrough):** Per-user `localStorage` checkbox tracker (`ke_emp_practice_v1_{uid}`) guiding beginners through: (1) Creating a `"Test - ..."` business with their own phone/WhatsApp & rich category details + publishing, (2) Finding it on `kedirectory.co.ke` via all 3 search paths (AI Search Bar, Town Directory dropdown, Featured Businesses search) & testing all 3 AIs, (3) Tapping Claim, signing up a test Owner account, and messaging Admin (`0741 986 556`) to approve, (4) Exploring Owner Dashboard (`Share & Link`, 5-step Edit Details + Gallery Photos, 4-step Booking Setup with items/KES prices/M-Pesa/rules, Page Health & Analytics, SMS Wallet), (5) End-to-end customer test (Call, WhatsApp, Map, AI Salesperson, Booking Form submission, `📋 My Bookings` 30-day tracker, Owner Dashboard refresh & Confirm, and phone SMS alerts), and (6) Messaging Admin to clean up test pages.
   - **Section 5 & 6:** 8-item Real Business Checklist, 30-second Google Maps Pin Guide, and placement/edit/daily rules.
   - **Section 7 (Payments, SMS Wallet Top-Up & Owner Pitch):** Clear side-by-side comparison of **Annual Plan (`KES 2,000/year`)** vs. **SMS Wallet Top-Up (`From KES 50, ~KES 1/SMS`)** explaining why owners top up for instant offline booking SMS alerts (`TALK-SASA`) while their listing page and 24/7 AI Chat remain 100% free, 3 simple pitch points, copyable WhatsApp Owner Claim Pitch template (`#copyPitchBtn`), and Admin Helpline (`0741 986 556`).

6. `robots.txt`:
   - Contains `User-agent: *` / `Disallow: /` to block all search engine crawlers from indexing employee portal routes.

7. `firebase.json` & `.firebaserc`:
   - Configures site `workers-kedirectory` with strict CSP, `X-Robots-Tag: noindex, nofollow`, `COOP: same-origin`, security headers, and no-cache headers on HTML/JS/CSS.

================================================================================
8. DOWNSTREAM CLAIM & OWNER PIPELINE (PHASES 3A & 3B COMPATIBILITY)
================================================================================
- Standalone Business Pages (`businesses/{routeDirectory}__{slug}`):
  * Public Engine URL: `https://kedirectory.co.ke/{routeDirectory}/{slug}/`
  * Orange Unclaimed Badge links to:
    `https://owners.kedirectory.co.ke/claim.html?dir=__business__&id={businessDocId}`
- Directory Listing Pages (`directories/{dirId}` listing `{listingId}`):
  * Public Engine URL: `https://kedirectory.co.ke/{dirSlug}/{listingSlug}/`
  * Orange Unclaimed Badge links to:
    `https://owners.kedirectory.co.ke/claim.html?dir={directoryId}&id={listingId}`
- Owner Claim Approval (`adminApproveClaim`):
  * When an owner claims a worker-created page, Admin approves in Admin Dashboard.
  * Backend atomically sets `ownerUid`, `verified: true`, grants a 14-day free trial, and creates a `workerNotifications` record (`type: 'page_claimed'`) alerting the recruiting employee.
  * The page automatically becomes locked from employee editing (`canEdit: false`), while `createdByWorkerUid` remains preserved so the employee continues seeing live page views and leads in `workerGetAnalytics`.
- Owner Payment Approval (`approvePayment`):
  * When the owner pays their annual subscription, Admin approves.
  * Backend unlocks the listing for +1 year and creates a `workerNotifications` record (`type: 'page_paid'`) notifying the employee that their created page has converted to paid.
- Lifecycle Scheduler (`runDailyLifecycleChecks`):
  * When an annual plan expires and locks, backend sends `workerNotifications` (`type: 'renewal_due'`) so the employee can follow up with the owner.

================================================================================
9. FILE INVENTORY & DEPLOYMENT COMMANDS
================================================================================
Local Repository: `C:\Users\stevehungi\Desktop\worker-dashboard\`
├── .firebaserc — Firebase default project `directory-engine-7a41f`
├── .gitignore — Ignores `.firebase/`, `firebase-debug*.log`, `.DS_Store`, `*.backup`
├── robots.txt — Blocks search engine crawlers (`Disallow: /`)
├── firebase.json — Hosting config for `workers-kedirectory` with strict CSP & security headers
├── index.html — Employee Sign-In + Forgot Password + dual claim/active gate
├── dashboard.html — Pipeline, Stats, Search, Live Views/Leads/Quality Badges, Data-Backed WhatsApp Pitch, Work Health & Post-Claim Analytics Tab (`workerGetAnalytics`, SVG chart, E-E-A-T tips), Notes, Alerts, Publish, live watcher
├── create-page.html — Create Business (Mode A) + Create Directory (Mode B) + Completeness Gate
├── edit-page.html — Edit Unclaimed Pages + Claim-Lock + 3-Regen AI Counter + live watcher
├── how-it-works.html — Beginner Employee Playbook, 3 AIs Guide, 6-Step End-to-End Practice Walkthrough, SMS Wallet vs Annual Plan explainer, Real Business Checklist, Maps Guide, WhatsApp Pitch Script
└── WORKER-KNOWLEDGE.md — This file (V1.7)

DEPLOYMENT & REPO COMMANDS:
- Deploy Hosting:
  `cd C:\Users\stevehungi\Desktop\worker-dashboard`
  `firebase deploy --only hosting`
- Git Commit & Push:
  `git add .`
  `git commit -m "Commit message"`
  `git push origin main`

================================================================================
10. PHASE SIGN-OFF & OPERATIONAL STATUS
================================================================================
- Phase 4A (Setup, Hosting & Employee Sign-In): COMPLETE & VERIFIED
- Phase 4B (Pipeline, Notes, Notifications & Publish): COMPLETE & VERIFIED
- Phase 4C (Create Business Page & Directory Hub): COMPLETE & VERIFIED
- Phase 4D (Edit Unclaimed Pages & Playbook): COMPLETE & VERIFIED
- Security Hardening (robots.txt, strict CSP, open-tab revocation, URL validation): COMPLETE & VERIFIED
- Phase 4E (Custom Domain & Ecosystem Verification): COMPLETE & VERIFIED
- Phase 5E (Work Health & Post-Claim Page Performance Analytics): COMPLETE & VERIFIED
- Employee Beginner Onboarding & End-to-End Sandbox Guide (`how-it-works.html` V1.7): COMPLETE & VERIFIED
- Live Custom Domain: `https://employee.kedirectory.co.ke`
- Ecosystem Status: All 4 Kedirectory portals (Public Engine V2.9.9, Owner Dashboard V2.9, Admin Dashboard V5.1, Employee Portal V1.7) are now fully operational, synchronized with Phase 5 Ecosystem Analytics & Page Health, and deployed.

CONTACT
Admin WhatsApp / Helpline: 0741 986 556
Email: stevemacharia356@gmail.com