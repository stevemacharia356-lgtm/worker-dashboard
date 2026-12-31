# WORKER-KNOWLEDGE.md — KEDIRECTORY EMPLOYEE PORTAL V2.2 (PHASE 3D COMPLETE: WORKS ALONGSIDE FRAMING, 5-TAB OWNER APP SYNC & STRICT NO-CATALOG RULE)

================================================================================
1. PROJECT OVERVIEW & ECOSYSTEM INTEGRATION
================================================================================
Mobile-friendly, responsive vanilla HTML/CSS/JS portal (now an installable PWA) built for Kedirectory's marketing team ("Employee Portal") to:
1. Create new category + town Directory Hubs on Kedirectory (mirroring Admin directory creation).
2. Create unclaimed business listings via the Hybrid Brain Matcher (auto-routing into existing published directories or creating standalone local pages).
3. Use SSRF-safe URL/Text Smart Auto-Fill to extract facts from business websites, social text, and Google Maps links.
4. Upload single cover/hero photos (WebP 1400px with AI-generated alt text in `kedirectory-images`), with automatic **Deterministic Branded Cover Banner** generation (`1400×788` WebP via `@resvg/resvg-js` + bundled `dejavu-fonts-ttf` + `sharp`) when no photo is uploaded.
5. Extract Google Maps coordinates at $0 cost via local regex and the `resolveMapLink` callable, with automatic **unlimited Kenyan Town-Center GPS fallback** (`resolveKenyaTownCenterAsync`: local verified map → permanent Firestore `townCoords` cache → free OpenStreetMap Nominatim locked to Kenya) when no exact pin is provided.
6. Edit unclaimed worker-created pages with smart-diff AI capped at 3 regenerations (contact/pin/photo edits cost 0 AI regens; exact pin/photo edits upgrade `coordinatesSource: 'exact_pin'` and `thumbnailSource: 'uploaded'`).
7. Manage follow-up notes on businesses (`workerNotes`).
8. Receive real-time alerts on page claims, subscription payments, upcoming renewals, creation failures, and **5-Lead Hot Lead Milestones** (`hot_lead_milestone` incl. `chatOpens`) (`workerNotifications`).
9. Generate 1-tap WhatsApp owner claim pitches pre-filled with live preview URLs, direct Owner Claim links, real page view/click traction when available, Free Online Shop / Zero-Commission Marketplace (0% commission), 24/7 AI assistant, 45-day free trial, and 20 free welcome SMS alerts (including in `create-page.html` `renderSuccessBanner`, synced in V2.0).
10. Trigger debounced manual site builds (dispatches to GitHub Actions Astro SSG).
11. Monitor personal Work Health (Claim Rate %, Paid Rate %, E-E-A-T Quality Score, daily/weekly pace) and live page performance (views, calls, WhatsApp, maps, book clicks, AI chats, leads) both pre-claim and post-claim via `workerGetAnalytics`.
12. Train zero-experience new employees step-by-step via the interactive beginner Playbook & end-to-end sandbox walkthrough (`how-it-works.html`, pre-cached offline for zero-data field reading).

FIREBASE PROJECT & LIVE ECOSYSTEM URLS:
- Firebase Project: `directory-engine-7a41f`
- 1. Public Engine (Astro SSG): `https://kedirectory.co.ke`
     Folder: `C:\Users\stevehungi\Desktop\directory-engine`
     Knowledge: `C:\Users\stevehungi\Desktop\directory-engine\ENGINE-KNOWLEDGE.md` (V3.4)
- 2. Owner Dashboard: `https://owners.kedirectory.co.ke`
     Folder: `C:\Users\stevehungi\Desktop\owner-dashboard`
     Knowledge: `C:\Users\stevehungi\Desktop\owner-dashboard\OWNER-KNOWLEDGE.md` (V3.5)
- 3. Admin Dashboard & Backend: `https://admin-dashboard-dc821.web.app`
     Folder: `C:\Users\stevehungi\Desktop\directory-dashboard`
     Knowledge: `C:\Users\stevehungi\Desktop\directory-dashboard\DASHBOARD-KNOWLEDGE.md` (V5.9)
- 4. Employee Portal (This App):
     Live Custom Domain: `https://employee.kedirectory.co.ke`
     Firebase Hosting Site: `workers-kedirectory` (`https://workers-kedirectory.web.app`)
     Local Folder: `C:\Users\stevehungi\Desktop\worker-dashboard`
     GitHub Repo: `https://github.com/stevemacharia356-lgtm/worker-dashboard.git`
     Knowledge: `C:\Users\stevehungi\Desktop\worker-dashboard\WORKER-KNOWLEDGE.md` (This file — V2.1)

================================================================================
2. CRITICAL BRANDING & ARCHITECTURE RULE (UI vs BACKEND)
================================================================================
- VISUAL FRONTEND UI BRANDING:
  All human-facing text uses "Employee" (`Employee Portal`, `Employee Sign In`, `Employee Dashboard`, `Employee Playbook`, `Employee accounts are provisioned by Kedirectory Admin`), NEVER "Worker".
- BACKEND & DATABASE COMPATIBILITY (100% UNTOUCHED):
  All backend Cloud Functions (`worker*`), Firestore collections (`workers`, `workerNotes`, `workerNotifications`, `workerRateLimits`), custom claims (`worker: true`), and database linkage fields (`directories.workerUids`, `businesses.createdByWorkerUid`, `listings.createdByWorkerUid`, `workerSource: 'worker_app'`) remain completely untouched so zero backend code changes, migrations, or database restructuring were required.

================================================================================
3. TECH STACK, PWA & RUNTIME CONFIGURATION (V2.0)
================================================================================
- Frontend Runtime: Vanilla HTML5 / CSS3 / ES6+ JavaScript + PWA (`manifest.webmanifest`, `sw.js`, `pwa.js`, `icons/`).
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
- Progressive Web App (PWA) & Smart Offline Shell (Phase 0B — V2.0):
  * **Branded PNG Icons (`icons/`):** Generated via `sharp` — navy `#0f172a` + blue `#0066cc` KE badge + orange `EMPLOYEE` pill: `icon-192.png` (192×192), `icon-512.png` (512×512), `icon-maskable-512.png` (512×512 full-bleed safe zone), `apple-touch-icon.png` (180×180 opaque iOS icon).
  * **Manifest (`manifest.webmanifest`):** `id: '/employee-app'`, `name: 'Kedirectory Employee Portal'`, `short_name: 'KE Employee'`, `start_url: '/dashboard.html'`, `scope: '/'`, `display: 'standalone'`, `orientation: 'portrait-primary'`, `theme_color: '#0f172a'`, `background_color: '#f8fafc'`, referencing `any` + `maskable` icons.
  * **Network-First Service Worker (`sw.js`, cache `'ke-employee-shell-v1'`):** Pre-caches `/`, `/index.html`, `/dashboard.html`, `/create-page.html`, `/edit-page.html`, `/how-it-works.html`, `/pwa.js`, `/manifest.webmanifest`, and `icons/*.png`. Uses Stale-While-Revalidate for `/how-it-works.html`, `/icons/`, and `/manifest.webmanifest` (instant zero-data Playbook reading); uses Network-First with cached-page → `/dashboard.html` / `/index.html` → inline offline fallback HTML (never Chrome's dinosaur) for dynamic pages and `/pwa.js`. Explicitly bypasses `/sw.js`, `/__/`, `/api/`, POST requests, and all cross-origin Firebase/Cloud Functions/Firestore calls.
  * **Employee PWA Manager (`pwa.js`):** Registers `/sw.js` across all 5 HTML pages; displays a prominent navy/blue **"📲 Install KE Employee App (< 1 MB)"** banner directly below `<header class="topbar">` (1-tap Android/Chrome `beforeinstallprompt`, automatic 2-step iPhone Safari guide, Chrome menu fallback, 7-day dismiss `ke_emp_install_dismissed_at`, automatically hidden when running `standalone`; verified installed on desktop as `Kedirectory Employee`); displays calm amber top offline banner (`"You are offline — showing saved info. Turn on mobile data or Wi-Fi to load latest updates or send orders."`), pauses live submit/create/save/publish/AI buttons (`data-ke-offline-paused="1"`), restores buttons on reconnect with green toast + dispatches `ke-back-online`.
  * **Offline-Safe Auth Gates & Pipeline Snapshot:** All 5 HTML pages check `user.getIdTokenResult(navigator.onLine)` so employees are never logged out when opening the app without mobile data. `dashboard.html` caches the last-known read-only pipeline (`localStorage` key `ke_emp_pipeline_cache_v1`) and restores it offline, then refreshes live on `ke-back-online`; `how-it-works.html` always opens cleanly offline (`revealGuide('Offline Mode', 'offline')`).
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
  * `employee.kedirectory.co.ke` explicitly added to Authentication → Settings → Authorized Domains.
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
  * `Content-Security-Policy`: `default-src 'self'; script-src 'self' 'unsafe-inline' https://www.gstatic.com; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob: https://storage.googleapis.com https://kedirectory-images.firebasestorage.app https://firebasestorage.googleapis.com; font-src 'self' data:; connect-src 'self' https://*.googleapis.com https://*.cloudfunctions.net https://*.firebaseio.com wss://*.firebaseio.com; frame-src 'self' https://directory-engine-7a41f.firebaseapp.com; manifest-src 'self'; worker-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; upgrade-insecure-requests`
  * `/sw.js`: `Cache-Control: no-cache, no-store, must-revalidate`
  * `/manifest.webmanifest`: `Content-Type: application/manifest+json`, `Cache-Control: public, max-age=3600`
  * Cache-Control on `**/*.@(js|css)` and `**/*.html`: `no-cache, no-store, must-revalidate`

================================================================================
5. SECURITY ARCHITECTURE, GATES & RATE LIMITS
================================================================================
1. AUTHENTICATION & INSTANT REVOCATION GATE:
   - Initial Gate: On every page, checks `user.getIdTokenResult(navigator.onLine).claims.worker === true` AND (when online) verifies `db.collection('workers').doc(user.uid).get()` exists with `active === true`. Offline sessions retain cached token read-only access without forced sign-out; `how-it-works.html` remains always readable offline.
   - Real-Time Open-Tab Revocation Watcher: Every authenticated page (`dashboard.html`, `create-page.html`, `edit-page.html`, `how-it-works.html`) attaches a live Firestore `onSnapshot` listener (`workerUnsub`) to `workers/{user.uid}` when online. If an Admin deactivates the employee from the Admin Dashboard, the listener triggers in < 1 second, terminates the session via `auth.signOut()`, and redirects to `index.html?reason=deactivated`.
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
     * **Phase 7 Auto Town-Center GPS:** Uses submitted pin (`coordinatesSource: 'exact_pin'`), or automatically resolves unlimited Kenyan Town-Center GPS via `resolveKenyaTownCenterAsync` (`coordinatesSource: 'town_center'`).
     * Runs Brain Matcher against existing published directories.
     * Runs 3-in-1 `generateListingContentBundle` IN MEMORY FIRST. On AI failure, writes zero half-baked records and logs notifications.
     * **Phase 7 Branded Cover Banner:** If no `thumbnail` was uploaded, generates and uploads a crisp `1400×788` WebP branded cover banner (`generateAndUploadBrandedBanner`, `thumbnailSource: 'generated_banner'`).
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
     * Optional `firstListing` applies Phase 7 auto Town-Center GPS fallback (`coordinatesSource: 'town_center'`) and Branded Cover Banner (`thumbnailSource: 'generated_banner'`) if omitted.
     * Creates published `directories/{dirSlug}` doc with `workerUids: [uid]` (optional `firstListing` sets `annualPriceKES: 2000`, Admin-overridable).
     * Marks build dirty and alerts Admin.

5. `workerUpdatePage({ directoryId, targetId, updates })`
   - Input: `{ directoryId: string ('__business__' or directory ID), targetId: string, updates: Object }`
   - Output: `{ success: true, aiRegenerated: boolean }`
   - Behavior:
     * Enforces ownership gate: only allowed when `ownerUid == null && verified !== true && createdByWorkerUid === uid`.
     * Smart-diff check: contact/coordinates/social/photo updates run at 0 AI cost (updating `coordinates` tags `coordinatesSource: 'exact_pin'`; uploading `thumbnail` tags `thumbnailSource: 'uploaded'`).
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
    - Behavior: Reads last 40 alerts from `workerNotifications` for the worker (`page_claimed`, `page_paid`, `renewal_due`, `page_creation_failed`, `hot_lead_milestone`).

11. `workerMarkNotificationRead({ notificationId?, markAll?: boolean })`
    - Input: `{ notificationId?: string, markAll?: boolean }`
    - Output: `{ success: true, updated?: number }`
    - Behavior: Marks one notification or all unread worker notifications as read.

12. `workerGetAnalytics({ days? })` (V1.6 — Phase 5E / V1.8 — Phase 7, in `functions/analytics.js`)
    - Input: `{ days?: number (7..90, default 30) }`
    - Output: `{ success: true, days, generatedAt, summary: { totalCreated, liveOnSite, pendingBuild, unclaimedCount, claimedCount, paidCount, renewalDueCount, claimRatePct, paidRatePct, avgQualityScore, createdToday, createdLast7d, createdLast30d, dailyCap, totalViewsPeriod, totalLeadsPeriod, totalCallsPeriod, totalWhatsappPeriod, totalMapsPeriod, totalBookClicksPeriod, totalChatOpensPeriod, totalBookingsPeriod, totalViewsAllTime, totalLeadsAllTime, claimedViewsAllTime, claimedLeadsAllTime, unclaimedViewsAllTime, unclaimedLeadsAllTime, bestPageName, bestPageViews }, dailySeries: Array<{ date, views, leads, callClicks, whatsappClicks, mapClicks }>, pages: Array<{ entityKey, targetType, directoryId, targetId, name, nicheDisplay, locationDisplay, url, claimUrl, phoneDisplay, whatsapp, claimed, paid, standingStatus, daysRemaining, liveOnSite, qualityScore, qualityGrade, qualityTips, period, allTime, createdAt }> }`
    - Behavior: Queries `directories` (`workerUids array-contains uid`) and `businesses` (`createdByWorkerUid == uid`), fetches `analyticsTotals` + `analyticsDaily` by `entityKey` so employees see full views and leads **both before and after an owner claims & pays**, computes E-E-A-T quality scores (`0–100`, awarding partial points for `coordinatesSource: 'town_center'` & `thumbnailSource: 'generated_banner'` vs full points for real shop pins & photos), and strips all sensitive owner email/financial fields.

SHARED CALLABLES:
- `checkBusinessDuplicate({ name, phone, location })`: Checks directories, businesses, and pending submissions. Returns `hasDuplicate: boolean` and `matches[]` with `claimDirectoryId` and `claimListingId`.
- `resolveMapLink({ url })`: Follows Google Maps redirects up to 7 hops, parses pins, viewport center, query params, place names, and validates against Kenya boundary coordinates.
- `extractBusinessDetails({ url?, rawText?, nicheFields? })`: SSRF-safe scraper and AI auto-filler. Parses websites, JSON-LD, meta tags, and pasted social text; returns extracted business facts.

================================================================================
7. FRONTEND PAGE INVENTORY & IMPLEMENTATION DETAILS
================================================================================
All pages are located in `C:\Users\stevehungi\Desktop\worker-dashboard\`:

1. `index.html` (Employee Sign-In & Password Reset — V2.0):
   - Clean card layout with KE brand badge and "Employee Portal" pill, PWA meta tags, manifest, icons, and `/pwa.js` (prominent install banner + offline banner).
   - Dual authentication check: `getIdTokenResult(navigator.onLine).claims.worker === true` AND (when online) `workers/{uid}.active === true`.
   - Offline-safe: retains cached token state without forced sign-out when `!navigator.onLine`.
   - Immediate sign-out and alert if account is inactive or not an employee.
   - Handles URL params `?reason=deactivated` and `?reason=unauthorized`.
   - Password visibility toggle (Show/Hide).
   - Inline "Forgot password?" toggle calling Firebase `sendPasswordResetEmail`.
   - Admin helpline contact in footer: `0741 986 556`.

2. `dashboard.html` (Employee Pipeline, Work Health & Page Performance Dashboard — V1.6 / V1.9 / V2.0):
   - Sticky topbar with navigation (`Dashboard`, `+ Create Page`, `How It Works`), unread notification bell badge, employee name, and sign out button.
   - PWA meta tags, manifest, icons, and `/pwa.js` (prominent navy/blue **"📲 Install KE Employee App (< 1 MB)"** banner directly below topbar + calm amber offline banner + reconnect refresh via `ke-back-online`).
   - Offline-safe auth gate + read-only Pipeline snapshot cached in `localStorage` (`ke_emp_pipeline_cache_v1`) and restored automatically when offline.
   - Real-time `onSnapshot` revocation watcher on `workers/{uid}` when online.
   - Hero bar with last build deployed timestamp and `🚀 Publish Now` button.
   - **Two View Tabs (`📋 My Pipeline` | `📊 Work Health & Page Performance`):**
     * **Tab 1 — `📋 My Pipeline`:** 6 Interactive Pipeline Stat Cards (`Created`, `Unclaimed`, `Claimed`, `Live on Site`, `Paid`, `Renewal Due`), search input, filter pills (`All`, `Unclaimed`, `Claimed`, `Live`, `Pending Build`, `Paid`, `Renewal Due`), business cards with standing badge (`45-Day Trial` with `daysRemaining`), live/type badges, Views/Leads/Quality badges, `View ↗`, data-backed `💬 WhatsApp Pitch` (Free Online Shop / 0% commission, 24/7 AI assistant, 45-day trial + 20 free SMS, real view/click traction), `Copy Claim Link`, `✏️ Edit` / `🔒 Owner Managed`, and `📝 Notes`.
     * **Tab 2 — `📊 Work Health & Page Performance` (`workerGetAnalytics`):** 7d / 30d / 90d range selector, 4 KPI cards (`Claim & Paid Conversion`, `Avg Page Quality`, `Creation Pace`, `Views & Leads`), inline SVG Daily Traffic & Leads chart, Lead Actions breakdown + Post-Claim Impact, and filterable **All Created Pages Performance (Pre-Claim & Post-Claim)** list with 8 metric chips and `✏️ Improve` links.
   - Follow-up Notes Modal (`workerListNotes` / `workerAddNote`) and Notifications Slide-Over Drawer (styled badges incl. `.notif-type-hot` `🔥 Hot Lead Milestone (5+ Leads)`, `.notif-type-paid`, `.notif-type-renewal`, `.notif-type-error`).

3. `create-page.html` (Hybrid Business & Directory Creator — V2.1):
   - Phase 1: Adds `proofreadKenyanText` (`runEmployeeProofread`), `#bizKeepExactSpelling` & `#dirKeepExactSpelling` overrides, `✨ Check Spelling (Kenyan-Safe)` buttons on Mode A & Mode B, and reserved niche slug checks (`town`, `item`, `shop`, `search`, `marketplace`, `business`, `about`, `privacy`, `api`, `admin`).
   - PWA meta tags, manifest, icons, `/pwa.js`, and offline-safe auth gate.
   - Two top mode tabs: Mode A (`+ Create Business Page`) & Mode B (`+ Create Directory Hub`).
   - Smart Auto-Fill Box (`extractBusinessDetails`), Live Duplicate Detector (`checkBusinessDuplicate`), Dynamic Niche Resolver (`workerResolveNiche`), ~200 Kenyan Town→County auto-fill (`TOWN_COUNTY`, Hindi = `Lamu County`), Google Maps Pin Extractor (`parseMapsLocal` + `resolveMapLink`), Single Cover Photo Upload (`workerUploadPhoto`, 8 MB limit -> 1400px WebP + AI alt text), Pre-Submit Completeness & URL Gate, and Success Banner (`renderSuccessBanner` updated in V2.0 to **45-day trial + 20 free welcome SMS alerts** & **0% commission Online Shop / Marketplace** pitch!).

4. `edit-page.html` (Unclaimed Page Editor & Smart-Diff AI — V2.1):
   - Phase 1: Adds `editProofBaseline` changed-field-only `proofreadKenyanText` check, `#editKeepExactSpelling` override, and `✨ Check Spelling (Kenyan-Safe)` button.
   - PWA meta tags, manifest, icons, `/pwa.js`, and offline-safe auth gate (displays calm `"Offline — Reconnect to Edit"` screen instead of signing out when offline).
   - Reads URL params `?dir={directoryId}&id={targetId}`, enforces Ownership Lock Screen once claimed, shows `AI Refreshes Used: X / 3` pill, edits all allowed business fields + cover photo, keeps Town/County/Niche/Slug fixed, saves via `workerUpdatePage` with instant `🚀 Publish Site Now`.

5. `how-it-works.html` (Complete Beginner Training Playbook & End-to-End Practice Guide — V1.9 / V2.0):
   - PWA meta tags, manifest, icons, `/pwa.js`, pre-cached via Stale-While-Revalidate in `sw.js`, and always readable offline (`revealGuide('Offline Mode', 'offline')` when `!navigator.onLine`).
   - Quick-nav jump bar (`#why-it-exists`, `#three-portals`, `#three-ais`, `#hands-on-test`, `#field-checklist`, `#maps-guide`, `#owner-pitch`).
   - Sections 1–7 covering why Kedirectory exists, the 3 portals, the auto-written blog & 3 Smart AIs, interactive 6-step practice tracker (`ke_emp_practice_v1_{uid}`), 8-item Real Business Checklist, 30-second Google Maps Pin Guide, Annual Plan (`KES 2,000/yr` after 45-day trial + 20 free SMS) vs SMS Wallet Top-Up explainer, copyable WhatsApp Pitch Script, and Admin Helpline (`0741 986 556`).

6. `manifest.webmanifest`: KE Employee PWA manifest (`#0f172a`, `start_url: '/dashboard.html'`).
7. `sw.js`: Network-First Service Worker (`ke-employee-shell-v1`, Stale-While-Revalidate for `how-it-works.html`, offline fallback HTML, bypasses Firebase/Cloud Functions/APIs).
8. `pwa.js`: Shared PWA & Offline manager (SW registration, prominent `< 1 MB` install banner, calm amber offline banner, button pause, reconnect toast + `ke-back-online` event).
9. `icons/`: Branded PNG icon set (`icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`).
10. `robots.txt`: Contains `User-agent: *` / `Disallow: /` to block all search engine crawlers from indexing employee portal routes.
11. `firebase.json` & `.firebaserc`: Configures site `workers-kedirectory` with strict CSP (incl. `manifest-src 'self'; worker-src 'self';`), `X-Robots-Tag: noindex, nofollow`, `COOP: same-origin`, `/sw.js` `no-cache`, `/manifest.webmanifest` content-type, security headers, and no-cache headers on HTML/JS/CSS.

================================================================================
8. DOWNSTREAM CLAIM & OWNER PIPELINE (PHASES 3A, 3B & 7 COMPATIBILITY)
================================================================================
- Standalone Business Pages (`businesses/{routeDirectory}__{slug}`):
  * Public Engine URL: `https://kedirectory.co.ke/{routeDirectory}/{slug}/`
  * Orange Unclaimed Badge links to: `https://owners.kedirectory.co.ke/claim.html?dir=__business__&id={businessDocId}`
- Directory Listing Pages (`directories/{dirId}` listing `{listingId}`):
  * Public Engine URL: `https://kedirectory.co.ke/{dirSlug}/{listingSlug}/`
  * Orange Unclaimed Badge links to: `https://owners.kedirectory.co.ke/claim.html?dir={directoryId}&id={listingId}`
- Owner Claim Approval (`adminApproveClaim`): Grants **45-day free trial**, credits **20 free welcome SMS alerts**, sets `ownerUid`/`verified: true`, sends `workerNotifications` (`page_claimed`), locks employee editing (`canEdit: false`), preserves `createdByWorkerUid` for analytics.
- Hot Lead Milestone (`trackAnalyticsEvent` / `maybeSendHotLead5Alert`): Fires one-time `workerNotifications` (`hot_lead_milestone`) when a claimed trial page crosses `>= 5` total lead events (incl. `chatOpens`).
- Owner Payment Approval (`approvePayment`): Unlocks +1 year and sends `workerNotifications` (`page_paid`).
- Lifecycle Scheduler (`runDailyLifecycleChecks`): Sends `workerNotifications` (`renewal_due`) when a trial or annual plan expires and locks.

================================================================================
9. FILE INVENTORY & DEPLOYMENT COMMANDS
================================================================================
Local Repository: `C:\Users\stevehungi\Desktop\worker-dashboard\`
├── .firebaserc — Firebase default project `directory-engine-7a41f`
├── .gitignore — Ignores `.firebase/`, `firebase-debug*.log`, `.DS_Store`, `*.backup`
├── robots.txt — Blocks search engine crawlers (`Disallow: /`)
├── firebase.json — Hosting config for `workers-kedirectory` with strict CSP (incl. `manifest-src`/`worker-src`), `/sw.js` no-cache, `/manifest.webmanifest` content-type & security headers
├── manifest.webmanifest — KE Employee PWA manifest (`#0f172a`, `start_url: '/dashboard.html'`)
├── sw.js — Network-First Service Worker (`ke-employee-shell-v1`, offline Playbook caching, offline fallback HTML)
├── pwa.js — Shared PWA installer banner (`< 1 MB`), calm amber offline banner, button pause & reconnect event
├── icons/ — Branded PNG app icon set (`icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`)
├── index.html — Employee Sign-In + Forgot Password + offline-safe dual claim/active gate + PWA
├── dashboard.html — Pipeline, Stats, Search, Live Views/Leads/Quality Badges, Data-Backed WhatsApp Pitch (45-day trial, 20 free SMS, Marketplace 0% commission), `hot_lead_milestone` badge, Work Health & Post-Claim Analytics Tab, offline pipeline cache (`ke_emp_pipeline_cache_v1`), Notes, Alerts, Publish, live watcher + PWA
├── create-page.html — Create Business (Mode A) + Create Directory (Mode B) + Completeness Gate + updated 45-day/20-SMS success pitch + offline-safe gate + PWA
├── edit-page.html — Edit Unclaimed Pages + Claim-Lock + 3-Regen AI Counter + offline-safe gate + PWA
├── how-it-works.html — Beginner Employee Playbook (always readable offline), 3 AIs Guide, 6-Step Practice Walkthrough, SMS Wallet vs Annual Plan explainer, Real Business Checklist, Maps Guide, WhatsApp Pitch Script + PWA
└── WORKER-KNOWLEDGE.md — This file (V2.2)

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
- Employee Beginner Onboarding & End-to-End Sandbox Guide (`how-it-works.html` V1.9): COMPLETE & VERIFIED
- Phase 7 Sync (45-day trial, 20 free SMS, Marketplace/AI Importer pitch, `hot_lead_milestone` badge, auto GPS & branded cover banner): COMPLETE & VERIFIED
- Phase 0B (Employee PWA, Branded PNG Icons, Network-First SW, Offline Playbook & Pipeline Snapshot, Prominent `< 1 MB` Install Banner & Doc Parity): COMPLETE & VERIFIED
- Phase 1 (Kenyan-Aware AI Proofreading, `Keep my exact spelling` Override & Reserved Niche Slug Checks in `create-page.html` & `edit-page.html`): COMPLETE & VERIFIED
- Phase 3D (Employee Portal Sync — "Works Alongside Your Existing Channels" framing in `how-it-works.html`, `dashboard.html` & `create-page.html` WhatsApp pitches, calm 5-tab Owner App sync, and strict no-catalog rule removing catalog-entry offer from pitch script): COMPLETE & VERIFIED
- Live Custom Domain: `https://employee.kedirectory.co.ke`
- Ecosystem Status: All 4 Kedirectory portals (Public Engine V3.4, Owner Dashboard V3.5, Admin Dashboard V5.9, Employee Portal V2.2) are fully operational, synchronized, installable PWAs, and deployed.

CONTACT
Admin WhatsApp / Helpline: 0741 986 556
Email: stevemacharia356@gmail.com