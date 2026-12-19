# NITS Telugu Network

### Distributed Event & Movie Ticket Management System for Telugu Students at NIT Silchar

**NITS Telugu Network** is a real-time community platform built for the Telugu student community at **National Institute of Technology, Silchar (NIT Silchar)**.

It provides a zero-build, static web platform for movie ticket bookings, dynamic UPI payments, OCR-assisted verification, automated confirmation emails, 184-seat auditorium allocation, and a full-featured administrative console.

🌐 **Live Website:** https://nitstelugu.in

---

## ✨ Student Booking Portal Features

- **3-Step Guided Flow:** `Details` → `Scan & Pay` → `Preview & Confirm` with an aligned progress indicator and back-navigation editing.
- **Live Student Email Detection:** Reads the signed-in session from the main portal (`nitstelugu`) via shared Firebase Auth persistence and transitions a live notice banner from spinner to verified email checkmark (students who are not signed in can still book).
- **Real-Time Admin Controls:** Syncs live with Firestore (`settings/paymentConfig` & `settings/bookingControl`) to pause/open individual years, update UPI IDs, and switch between fixed and open amounts—even updating Step 2 live before a screenshot is uploaded.
- **Dynamic UPI QR & Copy:** Generates instant payment QR codes client-side (`qrcode-generator`) with locked `&am=` when a fixed amount is configured, or without `&am=` when fixed amount is removed so students enter the amount in their UPI app. Includes a one-tap **Copy** button with fallback for mobile WebViews.
- **Smart Screenshot Upload & Inline Fallback:** Accepts JPG, PNG, and WEBP images (up to 5 MB), compresses them on an HTML5 Canvas (`≤ 450 KB` target), uploads to **Cloudinary** with a compact single-line progress bar and jittered retries, and falls back to the compressed inline copy if Cloudinary times out.
- **Non-Blocking UTR OCR:** Runs **Tesseract.js v5** in the background with grayscale contrast preprocessing to auto-fill UTR / UPI Ref / Transaction IDs without blocking manual typing.
- **Digital Movie Pass & 4-Second Flip:** Generates collision-safe Booking IDs (`crypto.getRandomValues`), displays a confirmation screen with an animated checkmark, automatically flips in 3D to the digital **Movie Pass** after 4 seconds, embeds a verification QR code, and exports a 3× high-resolution PNG pass (`html2canvas`).
- **Session & Network Resilience:** Blocks accidental duplicate UTR submissions in the same session, prevents duplicate Firestore writes on slow-network timeouts, unsubscribes live listeners and terminates OCR workers after submission, and recovers cleanly on browser back-forward cache (`pageshow`) or offline-to-online reconnects.

---

## 🛠️ Admin Dashboard — Complete Feature Breakdown

The Admin Dashboard (`admin.html`) is a responsive, single-page console organized into 8 modules with a shared real-time Firestore pipeline.

### 🔐 Access Control & Navigation Shell
- **Role-Gated Admin Sign-In:** Authenticates via Firebase Email/Password and verifies that `admins/{uid}` exists in Firestore; non-admin accounts are signed out immediately.
- **Responsive Layout:** Collapsible desktop sidebar, slide-out mobile drawer, and a sticky top header with dynamic page headings, live status pill, manual refresh button, and sign-out confirmation.
- **Header Notifications & Sound Alerts:** Notification bell displays a live badge of pending bookings with a dropdown of the 8 most recent unverified submissions (clickable to open booking details). Plays an optional `Web Audio API` double-beep when new student bookings arrive.
- **Keyboard & UX Polish:** `Escape` closes all modals and popovers; a global **+ Add Booking** button is accessible from every view.

### 1. Dashboard Overview
- **Live KPI Cards:** Tracks **Total Bookings**, **Verified Bookings**, and **Pending Bookings** in real time.
- **Year-Wise Bar Chart:** Displays proportional booking counts across `4th`, `3rd`, `2nd`, and `1st Year`.
- **Booking Status Donut Chart:** Interactive SVG donut breakdown showing exact counts and percentages for **Verified**, **Pending**, and **Failed** records.
- **Quick Actions:** One-click shortcuts to **Add Booking**, **Manage Seats**, **Export Data** (PDF / Excel / Booking Report modal), and **Booking Report**.
- **Year Sheets Strip:** Direct links to the 1st–4th Year Google Sheets paired with live booking counts per year.

### 2. All Bookings Management
- **Search, Filter & Sort:** Expanding debounced search (150ms across Name, Mobile, UTR/Txn ID, Branch, Booking ID, and Year), dropdown filters for **Year**, **Branch** (`CSE`, `ECE`, `EE`, `EIE`, `ME`, `CE`), and **Status** (`Verified`, `Submitted`, `Pending`, `Failed`), plus clickable column headers with `↑`/`↓` indicators.
- **Fraud & Duplicate Indicators:** Automatically highlights duplicate names and duplicate UTR numbers in red on unverified bookings.
- **Payment Proof Lightbox:** Click **View** on any row to inspect the uploaded screenshot in a dark lightbox, with **Open Full Screen** support (converts inline base64 backups into temporary Blob URLs so modern browsers open them cleanly).
- **One-Click Actions & Detail Modal:** Quick **Verify** (marks verified and triggers confirmation email) and **Reject** (marks failed and releases any held seat) buttons with double-click locks, plus a full detail modal supporting **Verify Payment**, **Reject**, and **Delete**.
- **Manual Add Booking Modal:** Allows admins to record offline/walk-in bookings (only Name and Year required; auto-generates Booking ID, defaults to the year's fixed amount if left blank, uploads optional screenshot, and syncs to the matching Year Sheet).
- **Scalable Table Controls:** Clickable `tel:` mobile numbers, 25 rows per page with windowed ellipsis pagination (`1 … 4 5 6 … 20`), and direct **Print**, **PDF**, and **CSV** exports of the currently filtered view.

### 3. Seat Mapping (184 Seats, Rows A–M)
- **Live Auditorium Map:** Visual layout of all **184 seats** (`A`: 12, `B`: 14, `C`: 13, `D`–`H`: split 15-seat rows, `I`–`K`: split 14-seat rows, aisle gap, `L`–`M`: split 14-seat rows) with **Total**, **Occupied**, and **Available** counters and color-coded seat states.
- **Priority Auto-Allocation Engine:** Automatically assigns seats to verified bookings in strict year priority (`4th → 3rd → 2nd → 1st Year`), ordered by booking timestamp, while blocking duplicate UTRs from claiming multiple seats (`seatPayments/{utrKey}`).
- **Manual Seat Controls:** Click any seat to inspect occupant details (Name, Year, Branch, Booking ID, Mobile, Booked Time, Payment Status, UTR) and **Assign** a waiting verified student, **Change Seat**, **Release Seat** (holds booking out of auto-allocation), or **Cancel Booking**, with an optional admin reason field.
- **Batch-Safe Sync & Reset:** Uses atomic Firestore transactions (`runTransaction`) for updates under 450 operations and automatically switches to chunked `writeBatch` commits (400 ops/batch) for large reallocations and **Reset Seat Map** so 184-seat operations never hit Firestore's 500-op limit.
- **Allocation History Table:** Live sorted log of every assigned seat, student, year, Booking ID, allocation mode (`auto`/`manual`), and admin reason.

### 4. Payments Accounting (Fixed-Amount Only)
- **3 Fixed-Amount KPI Cards:** All totals are computed strictly from **fixed-amount bookings**, automatically excluding open-amount UPI submissions and `Failed`/`Cancelled`/`Rejected` records:
  - **Submission Amount:** Total fixed amount across all active submissions (`Submitted`, `Pending`, and `Verified`).
  - **Received Amount:** Total fixed amount across `Verified` bookings only.
  - **Pending Verification:** Total fixed amount across unverified active submissions (`Submitted` + `Pending`).
  - Each card displays exact fixed-amount counts and explicitly notes how many open-amount bookings were excluded.
- **Transactions Table:** Searchable by Name, Booking ID, or UTR, displaying **Fixed Amount**, **Received**, **Payment Status**, **Payment Timestamp**, and **Verification** (`Verified`, `Pending`, or `Failed`), with open-amount bookings labeled `Open (UPI)`.
- **Live Recalculation:** Automatically recalculates totals and reports whenever **Payment Settings** are updated.

### 5. Payment Settings
- **Payment Mode Toggle:** Switch between **Same UPI for all years** and **Different for each year** (`1st`–`4th Year`) while preserving saved values for the inactive mode.
- **Per-Year UPI ID & Fixed Amount:** Validates UPI ID format (`name@bank`) and enforces positive whole-rupee amounts (`₹1+`) whenever fixed amount is active.
- **Remove Fixed Amount Toggles:** Independent per-year switches (`1st`–`4th Year`) that work in **both** payment modes—removing `&am=` from the student's UPI QR so they enter the amount in their UPI app, with live status hints (`Fixed: ₹X` vs `Open — student enters amount in UPI app`).
- **Pause Booking Controls:** Master **All years** switch plus individual `1st`–`4th Year` pause switches with live `Open`/`Paused` indicators.
- **Atomic Save & Dirty-State Guard:** Tracks unsaved edits (`input` and `change` events) so incoming Firestore snapshots never overwrite in-progress changes, then commits `settings/paymentConfig` and `settings/bookingControl` together in a single `writeBatch`.

### 6. Email Management
- **6 Live KPIs:** `Verified bookings`, `Eligible booked people`, `Emails sent`, `Emails not sent`, `Emails failed`, and `Emails pending`.
- **Tabbed Tracking & Diagnostics:** Switch between `Sent`, `Not Sent`, `Failed`, and `Pending` tabs with debounced search and clear non-sent explanations (e.g., student not logged in, admin-added booking, login not confirmed, or server error).
- **Send & Retry Controls:** Calls the Google Apps Script email endpoint with the admin's Firebase ID token and a 25-second `AbortController` timeout, guards against duplicate sends, and prompts for Gmail Sent verification before retrying interrupted deliveries.
- **Direct Exports:** Print, PDF, and CSV exports reflecting the active email tab and search query.

### 7. Reports & Multi-Format Exports
- **Dedicated Report Views:** **Booking Report**, **Payment Report** (with fixed-amount Submission / Received / Pending summary banner), and **Seat Allocation Report** (with seat allocation disclaimer banner), each filterable by **All Years** or `1st`–`4th Year`.
- **4 Export Formats:**
  - **Print:** Opens a clean, formatted A4 portrait print view with repeating table headers.
  - **PDF (`jsPDF` + `autoTable`):** Auto-scales font size by column count, replaces `₹` with `Rs.` for clean font rendering, and adds page numbers.
  - **CSV:** UTF-8 BOM encoded for Excel compatibility with formula-injection protection.
  - **Excel (`.xlsx` via SheetJS):** Auto-sized columns with formula-injection protection.

### 8. Settings
- Displays the signed-in admin email with **Sign Out**.
- Persists the **Beep on new booking** preference in `localStorage` with a **Play beep** volume test button.
- Summarizes live **Ticket fee** configuration (per year or unified), **184-seat auditorium capacity**, and priority allocation rules.
- Displays **Last sync** timestamp with a manual **Refresh** action.

---

## 🏗️ System Architecture

```text
                           ┌──────────────────────────┐
                           │          Users           │
                           │    Students / Admins     │
                           └────────────┬─────────────┘
                                        │
                                        ▼
                           ┌──────────────────────────┐
                           │  NITS Telugu Web Portal  │
                           │  Booking UI  │ Admin UI  │
                           │  (HTML / CSS / ES6 JS)   │
                           └────────────┬─────────────┘
                                        │
        ┌───────────────────┬───────────┴───────────┬───────────────────┐
        │                   │                       │                   │
        ▼                   ▼                       ▼                   ▼
┌───────────────┐   ┌───────────────┐       ┌───────────────┐   ┌───────────────┐
│ Firebase Auth │   │   Firebase    │       │  Cloudinary   │   │ Google Apps   │
│  (Student &   │   │   Firestore   │       │ Image Storage │   │ Script APIs   │
│  Admin UIDs)  │   │  (Real-Time)  │       │ (+ Inline FB) │   │ (Sheets/Mail) │
└───────────────┘   └───────┬───────┘       └───────────────┘   └───────┬───────┘
                            │                                           │
               ┌────────────┴────────────┐                 ┌────────────┴────────────┐
               ▼                         ▼                 ▼                         ▼
      ┌─────────────────┐       ┌─────────────────┐ ┌─────────────┐         ┌─────────────────┐
      │  Seat Mapping   │       │ Client-Side OCR │ │   Google    │         │ Gmail / Telegram│
      │ Engine (184 A-M)│       │  & QR / Exports │ │   Sheets    │         │  Notifications  │
      └─────────────────┘       └─────────────────┘ └─────────────┘         └─────────────────┘
```

---

## 🔄 End-to-End Booking & Admin Workflow

```text
Student Opens Booking Page
   │
   ├──► Live Firebase Auth Check (Email Detection Banner)
   └──► Live Firestore Settings Sync (Open/Paused Years, UPI ID, Fixed/Open Amount)
   │
   ▼
Step 1: Enter Details (Name, Year, Dept, Mobile, Policy Consent)
   │
   ▼
Step 2: Scan Dynamic UPI QR & Pay (Fixed ₹ or Open UPI App Amount)
   │
   ▼
Upload Payment Screenshot
   ├──► Canvas Compression ─► Cloudinary Upload (or ≤450 KB Inline Backup)
   └──► Tesseract.js OCR (Non-Blocking UTR Auto-Fill)
   │
   ▼
Step 3: Review Ticket Preview & Confirm Booking
   │
   ├──► Save to Firestore (movieBookings) + SHA-256 Email Claim
   ├──► Sync to Year-Wise Google Sheet (keepalive + retry)
   ├──► Register Student Email with Apps Script (localStorage retry queue)
   └──► Success Screen ─► 4s 3D Flip ─► Downloadable PNG Movie Pass
   │
   ▼
Admin Dashboard (Single Shared Snapshot + 160ms Coalesced UI + Beep Alert)
   │
   ├──► Verify Payment
   │      ├──► Auto-Allocate Seat (4th → 3rd → 2nd → 1st Year Priority)
   │      ├──► Move Fixed Amount from Pending → Received in Payments Menu
   │      └──► Trigger Automated Confirmation Email
   │
   └──► Reject / Delete
          └──► Mark Failed & Automatically Release Seat / UTR Locks
```

---

## 🧩 Core Modules Summary

| Module | Scope |
| :--- | :--- |
| **Student Booking UI** | 3-step form, live email banner, dynamic UPI QR, 4s 3D pass flip, 3× PNG download |
| **OCR & Media Pipeline** | Canvas compression, Cloudinary upload with retry/progress, ≤450 KB inline backup, Tesseract.js v5 |
| **Admin Auth & Shell** | Firebase Auth + `admins/{uid}` check, responsive sidebar/drawer, live bell popover, audio alerts |
| **Bookings & Overview** | Live KPIs, bar/donut charts, Year Sheets links, search/filter/sort, lightbox, Add Booking, pagination |
| **Seat Mapping Engine** | 184-seat map (`A-1`–`M-14`), priority auto-allocation, manual move/release/cancel, chunked batches |
| **Payments & Settings** | Fixed-amount Submission/Received/Pending KPIs, Same/Year-wise UPI, per-year fixed-amount & pause toggles |
| **Email Management** | Claim-verified Gmail confirmations, 6 KPIs, 4 status tabs, Send/Retry with duplicate & timeout guards |
| **Reports & Exports** | Year-filtered Booking, Payment, Seat, and Email reports via Print, PDF, CSV, and Excel (`.xlsx`) |

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | HTML5, CSS3 (Flexbox, Grid, Print Media), Vanilla JS (ES Modules, Web Crypto, Web Audio, Canvas) |
| **Database & Auth** | Firebase JS SDK `13.4.0` (Cloud Firestore & Firebase Authentication) |
| **Image Hosting** | Cloudinary (unsigned upload preset + client-side JPEG compression fallback) |
| **OCR, QR & Pass** | Tesseract.js `v5`, `qrcode-generator` `1.4.4`, `html2canvas` `1.4.1` |
| **Report Exports** | `jsPDF` `2.5.1`, `jspdf-autotable` `3.8.2`, SheetJS (`xlsx`) `0.18.5` |
| **Automations** | Google Apps Script (year-wise Google Sheets sync & Gmail confirmations), Telegram Bot alerts |
| **Hosting** | GitHub Pages (`nitstelugu.in`) |

---

## 🔥 Firestore Data Model

| Collection / Document | Purpose |
| :--- | :--- |
| `movieBookings/{docId}` | Booking records (`bookingId`, `name`, `year`, `branch`, `mobile`, `utr`, `amount`, `status`, `screenshotUrl`, `screenshotType`, `timestamp`, `createdAt`, `claimHash`, email delivery fields) |
| `settings/paymentConfig` | Active mode (`same` / `yearwise`), UPI IDs, fixed amounts, and per-year `removeFixedAmount` map |
| `settings/bookingControl` | Master `enabled` flag and per-year `yearWiseSettings` open/paused state |
| `seatConfig/main` | Auto-allocation rules (`autoAllocate`, `eligibleStatuses`, `rowOrder`, `fill`) |
| `seatAllocations/{seatId}` | Active seat assignments (`A-1`–`M-14`) with mode (`auto`/`manual`) and reason |
| `seatBookings/{bookingDocId}` | Booking-to-seat lock and admin release hold state |
| `seatPayments/{utrKey}` | Unique UTR lock preventing duplicate seat claims |
| `admins/{uid}` | Authorized admin UIDs permitted to access `admin.html` |

---

## ⚡ Performance, High-Traffic Handling & Security

### Burst & High-Traffic Design
- **Single Shared Admin Snapshot:** `admin.html` attaches one `movieBookings` listener shared across Analytics, Bookings, Payments, Emails, and Seat Mapping, coalescing rapid UI refreshes every 160ms and debouncing searches by 150ms.
- **No-Choke Student Submissions:** QR generation, Canvas compression, and Tesseract OCR execute client-side; Cloudinary uploads time out cleanly at 15s and fall back to the compressed inline copy; Firestore `addDoc` uses a 25s timeout without firing duplicate writes; settings listeners stop immediately after a successful booking.
- **Chunked Seat Commits:** Seat Mapping commits atomically via `runTransaction` up to 450 ops and seamlessly chunks larger updates/resets into 400-op `writeBatch` calls.

### Security Protections
- **Strict Admin Gating:** Verifies `admins/{uid}` on every sign-in and relies on Firestore Security Rules for server-side enforcement.
- **XSS & Formula-Injection Defense:** Escapes all dynamic HTML (`&`, `<`, `>`, `"`, `'`), validates screenshot URL protocols (`https:`, `http:`, `data:image/...;base64,`), sets `rel="noopener noreferrer"` and `opener = null` on external/print windows, and neutralizes leading `=`, `+`, `-`, `@` characters in inputs, CSV, and Excel exports.
- **Server-Side Recommendations:** Publish Firestore Security Rules restricting `admins`, `seat*`, and `movieBookings` reads/updates/deletes to verified `admins/{uid}` users (public reads only on `settings/paymentConfig` and `settings/bookingControl`), lock the Cloudinary unsigned preset to `jpg/png/webp` (`≤ 5 MB`), and wrap Google Apps Script `doPost` handlers with `LockService.getScriptLock()`.

> **Important:** Never commit private Firebase service account keys, Cloudinary API secrets, or Telegram Bot tokens to a public repository.

---

## 🚀 Setup & Deployment

1. Upload the booking page and `admin.html` to your GitHub Pages repository.
2. Create your admin user in Firebase Authentication and add a document at `admins/{uid}` in Cloud Firestore.
3. Publish Firestore Security Rules enforcing `admins/{uid}` authorization and booking field validation.
4. Sign in to `admin.html` → **Payment Settings**, configure your UPI ID(s), fixed/open amount toggles, and **Pause booking** switches, then click **Save** (bookings remain paused until configured).

---

## 👨‍💻 Developer

**Bukke Naveen Kumar Naik**

Computer Science & Engineering  
National Institute of Technology, Silchar

- GitHub: `NaveenKumar8824`
- LinkedIn: `bukkenaveenkumarnaik`

---

## 📄 Project Information

**Project:** NITS Telugu Network  
**Type:** Community & Event Management Platform  
**Domain:** `nitstelugu.in`  
**Primary Users:** Telugu Student Community at NIT Silchar  
**Status:** Production-Ready & Actively Maintained

---

## ⭐ Support

If you find this project helpful or interesting, consider giving the repository a ⭐ on GitHub.

**Built with ❤️ for the Telugu student community at NIT Silchar.**
