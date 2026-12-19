# NITS Telugu Network

### Distributed Event & Movie Ticket Management System for Telugu Students at NIT Silchar

**NITS Telugu Network** is a production-ready, zero-build community platform built for the Telugu student community at **National Institute of Technology, Silchar (NIT Silchar)**.

It provides a centralized, real-time web system for movie ticket bookings, dynamic UPI payments, OCR-assisted payment verification, automated confirmation emails, 184-seat auditorium allocation, fixed-amount financial accounting, and administrative reporting.

🌐 **Live Website:** https://nitstelugu.in

---

## 🏗️ System Architecture

```text
                                 ┌─────────────────────────────────┐
                                 │              USERS              │
                                 │      Students   │    Admins     │
                                 └────────┬────────┴───────┬───────┘
                                          │                │
                                          ▼                ▼
                      ┌──────────────────────────┐  ┌──────────────────────────┐
                      │  Student Booking Portal  │  │     Admin Dashboard      │
                      │   (movie-tickets.html)   │  │       (admin.html)       │
                      │  • 3-Step Booking UI     │  │  • 8 Management Modules  │
                      │  • Canvas Compression    │  │  • Single Shared Stream  │
                      │  • Tesseract.js v5 OCR   │  │  • 184-Seat Engine       │
                      │  • UPI & Pass QR Gen     │  │  • Fixed-Amount Ledger   │
                      │  • 3x PNG Pass Export    │  │  • PDF/CSV/Excel Exports │
                      └─────┬──────────┬─────────┘  └─────┬──────────┬─────────┘
                            │          │                  │          │
          ┌─────────────────┘          │                  │          └─────────────────┐
          │                            ▼                  ▼                            │
          │                 ┌───────────────────────────────────────┐                  │
          │                 │      Firebase (JS SDK 13.4.0)         │                  │
          │                 │  ┌─────────────────┬───────────────┐  │                  │
          │                 │  │  Firebase Auth  │   Firestore   │  │                  │
          │                 │  │  • Student App  │  • Bookings   │  │                  │
          │                 │  │    (nitstelugu) │  • Settings   │  │                  │
          │                 │  │  • Admin UIDs   │  • Seat Maps  │  │                  │
          │                 │  │    (admins/uid) │  • UTR Locks  │  │                  │
          │                 │  └─────────────────┴───────────────┘  │                  │
          │                 └───────────────────┬───────────────────┘                  │
          ▼                                     │                                      ▼
┌─────────────────────┐                         │                       ┌─────────────────────────┐
│     Cloudinary      │                         │                       │   Google Apps Script    │
│ • Unsigned Upload   │                         │                       │  ┌───────────────────┐  │
│ • 15s Timeout/Retry │                         ▼                       │  │ 4 Year-Wise Sheet │  │
│ • <=450 KB Inline   │             ┌───────────────────────┐           │  │ Sync Webhooks     │  │
│   Backup Fallback   │             │  Real-Time Sync Bus   │           │  ├───────────────────┤  │
└─────────────────────┘             │  • Live UPI & Pause   │           │  │ Gmail Confirm API │  │
                                    │  • 160ms Coalesced UI │           │  │ (SHA-256 Claim +  │  │
                                    │  • Audio Beep Alerts  │           │  │  ID Token Auth)   │  │
                                    └───────────────────────┘           │  └───────────────────┘  │
                                                                        └─────────────────────────┘
```

### Architectural Layers

1. **Presentation & Client Compute Layer (GitHub Pages):** Both portals run as self-contained static HTML/CSS/ES6-Module apps. Heavy compute—QR generation, image resizing/compression, OCR text recognition, and PNG/PDF/Excel generation—executes locally in each user's browser so simultaneous bookings never contend for a backend server.
2. **Dual-Project Auth & Real-Time Data Layer (Firebase `13.4.0`):**
   - The booking page connects read-only to the main `nitstelugu` Firebase app to detect a student's signed-in email across `IndexedDB`/`localStorage`/`sessionStorage`, and connects to the `movie-tickets-booking-a1545` project for live settings and booking writes.
   - The admin dashboard authenticates against `movie-tickets-booking-a1545` and enforces role verification against `admins/{uid}`.
3. **Resilient Media Layer (Cloudinary + Inline Fallback):** Payment screenshots are compressed client-side via Canvas (`≤ 450 KB` JPEG) and uploaded to Cloudinary in the background. If Cloudinary times out or fails under poor mobile connectivity, the booking automatically preserves the compressed inline copy so verification never stalls.
4. **Automation & Reporting Layer (Google Apps Script):** Four year-wise Apps Script endpoints mirror bookings to `1st`–`4th Year` Google Sheets asynchronously (`keepalive` + jittered retries), while a dedicated Email API registers student email claims (`SHA-256`) and sends verified confirmation emails via Gmail.

---

## 🔄 End-to-End Movie Ticket Booking & Admin Workflow

```text
STUDENT SIDE (movie-tickets.html)
═════════════════════════════════════════════════════════════════════════════

Student Opens Booking Page
   ├──► Main Portal Auth Check ──► Email Banner (Spinner -> Verified Email ✓ / Info)
   │                               + Retries queued email registrations (localStorage)
   └──► Live Firestore Sync    ──► Open/Paused Years, UPI Mode, Fixed vs. Open Amount
   │
   ▼
Step 1: Enter Details
   • Full Name, Open Year, Department, 10-digit Mobile (+91), Policy Consent
   • Pre-generates collision-safe Booking ID (crypto.getRandomValues)
   │
   ▼
Step 2: Scan & Pay + Proof Upload
   ├──► Fixed Amount ON  ──► UPI QR with locked &am=₹X + Copy UPI ID
   └──► Fixed Amount OFF ──► UPI QR without &am= (student enters amount in UPI app)
   │                         (Auto-updates live if Admin changes UPI/pauses year before upload)
   │
   ├──► Upload Payment Screenshot (JPG / PNG / WEBP, <= 5 MB)
   │      ├──► Single-line status bar (thumb + filename + progress bar + spinner -> ✓)
   │      ├──► Canvas Compression (<= 450 KB JPEG) ─► Cloudinary (15s + jittered retry)
   │      │                                            └─► Fallback: Compressed Inline Copy
   │      └──► Background Tesseract.js OCR (non-blocking UTR auto-fill; manual entry always open)
   │
   ▼
Step 3: Review Ticket Preview & Confirm
   • Validates online status, UTR format (6–40 chars), session duplicate-UTR guard & open year
   • Waits up to 10s for active upload (uses compressed backup if slower)
   • Generates SHA-256 email claimHash (if student is signed in)
   │
   ▼
Save Booking to Firestore (movieBookings, status: "Submitted", 25s timeout)
   ├──► Cleanup: Stops live settings listeners & terminates OCR worker
   ├──► Background Sync 1: Year-Wise Google Sheet (1st–4th Year, keepalive + retry)
   ├──► Background Sync 2: Email Apps Script registration (7-day localStorage retry queue)
   └──► Success Chime + Confirmation Card (Booking ID + Student Email Notice)
          │
          ▼ (4-second countdown bar or "View Pass Now ->")
     3D Flip ─► Digital Movie Pass (Submitted ✓ + Pass QR + 3x PNG Download)


ADMIN SIDE (admin.html)
═════════════════════════════════════════════════════════════════════════════

Admin Sign-In (Firebase Auth + admins/{uid} Firestore Check)
   │
   ▼
Single Shared Real-Time Snapshot (movieBookings, 160ms coalesced UI)
   ├──► New Student Booking Alert: Optional Web Audio Beep + Toast + Bell Badge
   └──► Updates: Overview Charts, Bookings Table, Payments, Emails, Reports, Seat Map
   │
   ▼
Admin Review (Search, Filters, Duplicate Name/UTR Highlight, Lightbox Proof Viewer)
   │
   ├──► VERIFY PAYMENT (status: "Verified")
   │      ├──► Confirmation Email: Apps Script sends Gmail (ID token + duplicate guard)
   │      │    └─► Tracked in Email Management (Sent / Not Sent / Failed / Pending + Retry)
   │      ├──► Seat Auto-Allocation (184 Seats, Rows A–M):
   │      │    • Priority: 4th -> 3rd -> 2nd -> 1st Year, then earliest booking timestamp
   │      │    • Blocks duplicate UTRs from claiming multiple seats (seatPayments lock)
   │      │    • Commits via runTransaction (<= 450 ops) or chunked writeBatch (400/batch)
   │      └──► Payments Accounting (Fixed-Amount Only):
   │           • Moves fixed amount from Pending Verification -> Received Amount
   │           • Excludes open-amount UPI & failed/cancelled bookings from totals
   │
   └──► REJECT / DELETE (status: "Failed" or deleted)
          └──► Releases seatAllocations, seatBookings & seatPayments locks automatically
```

---

## ✨ Student Booking Portal Features (`movie-tickets.html`)

- **3-Step Guided Flow:** `Details` → `Scan & Pay` → `Preview & Confirm` with an aligned step indicator and back-navigation editing.
- **Live Email Detection Banner:** Smoothly transitions from a loading spinner to a verified green checkmark with the student's email when logged into the main portal, or an informational notice if browsing logged out (booking stays enabled).
- **Dynamic UPI QR & Live Settings Sync:** Syncs live with Firestore to lock/unlock years, switch UPI IDs, and toggle between fixed amounts (`&am=₹X`) and open UPI amounts (no `&am=`, displayed as `As paid`, never labeled "free"). Includes one-tap **Copy UPI ID** with mobile WebView fallback.
- **Smart Upload Bar & Inline Fallback:** Compact single-line upload bar showing thumbnail preview, filename, animated progress track, checkmark state, and retry button. Compresses images client-side (`≤ 450 KB`) and seamlessly falls back to inline storage if Cloudinary is slow or unreachable.
- **Non-Blocking OCR:** Reuses a single **Tesseract.js v5** worker with grayscale contrast enhancement and init/scan timeouts (`15s` / `18s`) to auto-detect UTR numbers without locking manual input or the **Preview Ticket →** button.
- **Digital Movie Pass & 4-Second 3D Flip:** Plays a success chime, displays the booking confirmation and auto-email notice, flips in 3D after 4 seconds to the **Movie Pass** with an embedded verification QR, and exports a 3× high-resolution PNG pass (`html2canvas`).
- **Network & Lifecycle Hygiene:** Blocks duplicate UTR submissions per session (`sessionStorage`), prevents duplicate Firestore writes on slow-network timeouts, unsubscribes live listeners and terminates OCR workers after submission, and recovers cleanly on `pageshow` (`bfcache`) or `online` reconnects.

---

## 🛠️ Admin Dashboard — Complete Feature Breakdown (`admin.html`)

### 🔐 Access Control & Navigation Shell
- **Role-Gated Admin Sign-In:** Authenticates via Firebase Email/Password and verifies `admins/{uid}` in Firestore; unauthorized accounts are signed out immediately.
- **Responsive Layout:** Collapsible desktop sidebar, slide-out mobile drawer, sticky header with dynamic page headings, live indicator pill, refresh button, global **+ Add Booking** trigger, and sign-out confirmation.
- **Notifications & Audio Alerts:** Header bell badge shows live pending count with a dropdown of the 8 most recent unverified bookings (clickable to open details) plus optional `Web Audio API` double-beep alerts for incoming student bookings.

### 1. Dashboard Overview
- **Live KPI Cards:** Tracks **Total Bookings**, **Verified Bookings**, and **Pending Bookings**.
- **Year-Wise Bar Chart:** Proportional booking counts across `4th`, `3rd`, `2nd`, and `1st Year`.
- **Booking Status Donut Chart:** SVG breakdown showing exact counts and percentages for **Verified**, **Pending**, and **Failed** bookings.
- **Quick Actions & Year Sheets:** One-click shortcuts to **Add Booking**, **Manage Seats**, **Export Data** (PDF / Excel / Booking Report), **Booking Report**, and direct links to `1st`–`4th Year` Google Sheets with live booking counters.

### 2. All Bookings Management
- **Search, Filter & Sort:** Expanding debounced search (`150ms`) across Name, Mobile, UTR/Txn ID, Branch, Booking ID, and Year; dropdown filters for **Year**, **Branch** (`CSE`, `ECE`, `EE`, `EIE`, `ME`, `CE`), and **Status** (`Verified`, `Submitted`, `Pending`, `Failed`); clickable column sorting (`↑`/`↓`) with legacy `txnId` and doc-ID fallbacks.
- **Fraud & Duplicate Highlights:** Automatically flags duplicate names and duplicate UTR numbers in red on unverified bookings.
- **Screenshot Lightbox:** Dark full-screen proof viewer with **Open Full Screen** support (converts inline base64 backups into temporary Blob URLs and revokes them on close).
- **Quick Actions & Detail Modal:** Double-click-locked **Verify** (marks verified + triggers confirmation email) and **Reject** (marks failed + releases seat) row buttons, plus a detail modal supporting **Verify Payment**, **Reject**, and **Delete**.
- **Manual Add Booking Modal:** Records walk-in/offline bookings (only Name and Year required; auto-generates Booking ID, defaults to the year's fixed amount if blank, supports optional screenshot upload, and syncs to the matching Year Sheet).
- **Pagination & Table Exports:** Clickable `tel:` mobile numbers, 25 rows/page with windowed ellipsis pagination (`1 … 4 5 6 … 20`), and direct **Print**, **PDF**, and **CSV** exports of the filtered view.

### 3. Seat Mapping (184 Seats, Rows A–M)
- **Live Auditorium Map:** Interactive **184-seat** layout (`A`: 12, `B`: 14, `C`: 13, `D`–`H`: split 15-seat rows, `I`–`K`: split 14-seat rows, aisle gap, `L`–`M`: split 14-seat rows) with **Total**, **Occupied**, and **Available** counters.
- **Priority Auto-Allocation Engine:** Automatically seats verified bookings in strict year order (`4th → 3rd → 2nd → 1st Year`, then booking timestamp) while deduplicating `seatPayments/{utrKey}` locks so one UTR cannot hold multiple seats.
- **Manual Seat Controls:** Select any seat to view occupant details and **Assign**, **Change Seat**, **Release Seat** (holds booking out of auto-allocation), or **Cancel Booking** with an optional admin reason.
- **Batch-Safe Sync & Reset:** Uses atomic `runTransaction` for updates up to 450 operations and switches automatically to chunked `writeBatch` commits (`400` ops/batch) for full 184-seat reallocations and **Reset Seat Map**.
- **Allocation History:** Live sorted table of all allocated seats, student details, allocation mode (`auto`/`manual`), and reason.

### 4. Payments Accounting (Fixed-Amount Only)
- **3 Fixed-Amount KPI Cards:** Calculated strictly from **fixed-amount bookings**, automatically excluding open-amount UPI submissions and `Failed`/`Cancelled`/`Rejected` records:
  - **Submission Amount:** Total fixed amount across all active submissions (`Submitted`, `Pending`, and `Verified`).
  - **Received Amount:** Total fixed amount across `Verified` bookings only.
  - **Pending Verification:** Total fixed amount across unverified active submissions (`Submitted` + `Pending`).
  - Each card notes how many fixed-amount bookings are counted and how many open-amount records were excluded.
- **Transactions Table & Live Recalculation:** Searchable by Name, Booking ID, or UTR with **Fixed Amount**, **Received**, **Payment Status**, **Payment Timestamp**, and **Verification** (`Verified`, `Pending`, `Failed`) columns; open-amount rows display `Open (UPI)`. Recalculates automatically whenever **Payment Settings** change.

### 5. Payment Settings
- **Payment Mode Switch:** Toggle between **Same UPI for all years** and **Different for each year** (`1st`–`4th Year`) while preserving saved values for the hidden mode.
- **Per-Year UPI & Fixed Amount Validation:** Validates UPI ID format (`name@bank`) and enforces positive whole-rupee amounts (`₹1+`) whenever fixed amount is active.
- **Remove Fixed Amount Switches:** Independent per-year toggles (`1st`–`4th Year`) that work in **both** payment modes, showing live status hints (`Fixed: ₹X` vs `Open — student enters amount in UPI app`).
- **Pause Booking Controls:** Master **All years** pause switch plus individual `1st`–`4th Year` switches with live `Open`/`Paused` indicators.
- **Atomic Batch Save & Dirty Guard:** Listens to both `input` and `change` events so incoming Firestore snapshots never overwrite unsaved edits, committing `settings/paymentConfig` and `settings/bookingControl` together in a single `writeBatch`.

### 6. Email Management
- **6 Live KPIs:** `Verified bookings`, `Eligible booked people`, `Emails sent`, `Emails not sent`, `Emails failed`, and `Emails pending`.
- **Tabbed Diagnostics & Delivery Control:** Filter across `Sent`, `Not Sent`, `Failed`, and `Pending` tabs with debounced search, explicit non-sent reasons, manual **Send / Retry Email** (with `25s` timeout, Firebase ID token auth, duplicate-send guard, and Gmail Sent check for interrupted sends), and direct Print / PDF / CSV exports.

### 7. Reports & Multi-Format Exports
- **4 Report Types:** **Booking Report**, **Payment Report** (with fixed-amount Submission / Received / Pending totals summary), **Seat Allocation Report** (with allocation notice), and **Email Report**, filterable by **All Years** or `1st`–`4th Year`.
- **4 Export Formats:**
  - **Print:** Formatted A4 portrait print sheet with repeating headers.
  - **PDF (`jsPDF` + `autoTable`):** Dynamic font sizing, `Rs.` currency formatting, and page numbering.
  - **CSV:** UTF-8 BOM encoded with formula-injection protection.
  - **Excel (`.xlsx` via SheetJS):** Auto-sized columns with formula-injection protection.

### 8. Settings
- Displays signed-in admin email and **Sign Out**, persists **Beep on new booking** in `localStorage` with a **Play beep** volume test, summarizes live ticket fees and 184-seat rules, and shows the **Last sync** time with a manual **Refresh** button.

---

## 🔥 Firestore Data Model

| Collection / Document | Purpose |
| :--- | :--- |
| `movieBookings/{docId}` | Booking records (`bookingId`, `name`, `year`, `branch`, `mobile`, `utr`, `amount`, `status`, `screenshotUrl`, `screenshotType`, `timestamp`, `createdAt`, `studentSignedIn`, `claimHash`, email status fields) |
| `settings/paymentConfig` | Active mode (`same` / `yearwise`), UPI IDs, fixed amounts, and per-year `removeFixedAmount` flags |
| `settings/bookingControl` | Master `enabled` flag and per-year `yearWiseSettings` open/paused flags |
| `seatConfig/main` | Auto-allocation rules (`autoAllocate`, `eligibleStatuses`, `rowOrder`, `fill`, `allocateAfter`) |
| `seatAllocations/{seatId}` | Active seat assignments (`A-1`–`M-14`) with mode (`auto`/`manual`) and reason |
| `seatBookings/{bookingDocId}` | Booking-to-seat lock and admin release hold state |
| `seatPayments/{utrKey}` | Unique UTR lock preventing duplicate seat allocation |
| `admins/{uid}` | Whitelisted administrator UIDs authorized to access `admin.html` |

---

## ⚡ High-Traffic Resilience & Security

### High-Traffic Design
- **Zero-Choke Client Architecture:** QR generation, Canvas compression, and Tesseract OCR run on the student's device; Firestore `addDoc` writes to independent auto-ID documents with zero write contention across simultaneous users.
- **Shared Admin Listener & Coalesced Rendering:** `admin.html` maintains a single `movieBookings` snapshot listener shared across all views and Seat Mapping, coalescing burst updates every `160ms` and debouncing searches by `150ms`.
- **Apps Script Burst Awareness:** Google Apps Script enforces 30 concurrent executions per Google account; Sheet sync and Email registration run asynchronously *after* Firestore succeeds, so student booking confirmation is never blocked and Firestore remains the authoritative source of truth.

### Security Protections
- **Strict Admin Authorization:** Verifies `admins/{uid}` on sign-in and relies on Firestore Security Rules for server-side enforcement.
- **XSS & Formula-Injection Defense:** Escapes all dynamic HTML (`&`, `<`, `>`, `"`, `'`), validates image URL protocols (`https:`, `http:`, `data:image/...;base64,`), sets `rel="noopener noreferrer"` and `w.opener = null` on external/print windows, and neutralizes leading `=`, `+`, `-`, `@` characters in inputs, CSV, and Excel exports.
- **Collision-Safe IDs & Claim Hashing:** Booking IDs use `crypto.getRandomValues` with rejection sampling; automated email linking verifies Firebase ID tokens + SHA-256 `claimHash` server-side.

### Recommended Firestore Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isAdmin() {
      return request.auth != null
        && exists(/databases/$(database)/documents/admins/$(request.auth.uid));
    }

    match /admins/{uid} {
      allow read: if request.auth != null && request.auth.uid == uid;
      allow write: if false;
    }

    match /settings/{docId} {
      allow read: if docId in ['paymentConfig', 'bookingControl'];
      allow write: if isAdmin();
    }

    match /movieBookings/{id} {
      allow create: if request.resource.data.keys().hasOnly([
          'bookingId','name','mobile','year','branch','utr','amount',
          'status','screenshotUrl','screenshotType','timestamp',
          'createdAt','studentSignedIn','claimHash'
        ])
        && request.resource.data.status == 'Submitted'
        && request.resource.data.name is string
        && request.resource.data.name.size() >= 2
        && request.resource.data.name.size() <= 80
        && request.resource.data.mobile is string
        && request.resource.data.mobile.matches('^\\+91[0-9]{10}$')
        && request.resource.data.utr is string
        && request.resource.data.utr.size() >= 6
        && request.resource.data.utr.size() <= 40
        && request.resource.data.screenshotUrl.size() <= 700000;
      allow read, update, delete: if isAdmin();
    }

    match /seatConfig/{id}      { allow read, write: if isAdmin(); }
    match /seatAllocations/{id} { allow read, write: if isAdmin(); }
    match /seatBookings/{id}    { allow read, write: if isAdmin(); }
    match /seatPayments/{id}    { allow read, write: if isAdmin(); }
  }
}
```

> **Security Checklist:** Never commit Firebase service account keys, Cloudinary API secrets, or Telegram Bot tokens to GitHub. Restrict your Cloudinary unsigned upload preset to `jpg, png, webp` (`≤ 5 MB`) and wrap Apps Script `doPost` handlers with `LockService.getScriptLock()` (`tryLock(15000)`).

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | HTML5, CSS3 (Flexbox, CSS Grid, A4 Print Media), Vanilla JS (ES Modules, Web Crypto, Web Audio, Canvas) |
| **Database & Auth** | Firebase JS SDK `13.4.0` (Cloud Firestore & Firebase Authentication) |
| **Image Hosting** | Cloudinary (unsigned upload preset + client-side Canvas JPEG fallback) |
| **OCR, QR & Pass** | Tesseract.js `v5`, `qrcode-generator` `1.4.4`, `html2canvas` `1.4.1` |
| **Exports** | `jsPDF` `2.5.1`, `jspdf-autotable` `3.8.2`, SheetJS (`xlsx`) `0.18.5` |
| **Automations** | Google Apps Script (4 Year-Wise Google Sheets & Gmail Confirmation API), Telegram Bot alerts |
| **Hosting** | GitHub Pages (`nitstelugu.in`) |

---

## 🚀 Setup & Deployment

1. **Deploy Static Files:** Upload `movie-tickets.html` (renamed to match your live booking route if needed) and `admin.html` to your GitHub Pages repository.
2. **Create Admin Account:** Add your admin email/password in Firebase Authentication and create a matching document at `admins/{your_uid}` in Cloud Firestore.
3. **Publish Security Rules:** Apply the Firestore Security Rules above and harden your Cloudinary unsigned preset + Apps Script locks.
4. **Configure Payment Settings:** Sign in to `admin.html` → **Payment Settings**, enter your UPI ID(s), set fixed/open amount toggles and **Pause booking** switches, and click **Save** (bookings remain paused by default until saved).

---

## 📈 Future Improvements

- Venue QR check-in scanner for fast physical ticket distribution
- Multi-movie / multi-show selector with isolated seat maps per show
- Automated UPI payment reconciliation via bank/gateway webhooks
- Granular admin roles (Payment Verifier vs. Super Admin)
- Progressive Web App (PWA) installability and offline pass caching

---

## 👨‍💻 Developer

**Bukke Naveen Kumar Naik**

Computer Science & Engineering  
National Institute of Technology, Silchar

- GitHub: `NaveenKumar8824`
- LinkedIn: `bukkenaveenkumarnaik`

---

## 📄 Project Information

- **Project:** NITS Telugu Network
- **Type:** Community Event & Movie Ticket Management Platform
- **Domain:** `nitstelugu.in`
- **Primary Users:** Telugu Student Community at NIT Silchar
- **Status:** Production-Ready & Actively Maintained

---

## ⭐ Support

If you find this project helpful or interesting, consider giving the repository a ⭐ on GitHub.

**Built with ❤️ for the Telugu student community at NIT Silchar.**
