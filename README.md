# <img src="assets/logo.png" alt="ReclaimX Logo" width="32" align="absmiddle" /> ReclaimX HITAM — Cloud Campus Belongings Portal

ReclaimX is a full-stack campus lost-and-found web portal designed to help students and administrators report, track, and reunite misplaced belongings in real time.

## ✨ Key Features

* **OTP Email Verification & 90s Cooldown:** Secures account registration and password resets using 10-minute expiring 6-digit one-time passcodes over SMTP, protected by a 1m 30s resend cooldown timer on both the frontend and backend.
* **Campus Domain & Admin Passcode Access Control:** Restricts standard student accounts to institutional email addresses (`@hitam.org`), while allowing authorized administrators to unlock personal email registration via a timing-safe Admin Passcode check.
* **Blind Ownership Verification & 4-Digit Handover PINs:** Finders can attach hidden verification questions to found items. Claimants submit proof of ownership, and once approved, receive a 4-digit Handover PIN and finder contact details to verify in-person pickup on campus.
* **Role-Based Access Control (RBAC) & PII Privacy:**
  * **Guests:** Browse live lost/found items and public details while reporter emails and phone numbers remain masked.
  * **Registered Users:** File lost/found reports with client-side WebP compression, manage outgoing/incoming ownership claims, generate personal Asset QR stickers, and mark lost items as found.
  * **System Admins:** Promote/demote users in the Admin Directory, audit claim logs (with repeated-rejection spam flags and IP logging), override item status, review user feedback, and export filtered records to CSV.
* **Smart Attribute Cross-Matcher & Instant SMTP Alerts:** Automatically calculates weighted similarity scores across **Item Type (40%)**, **Color (30%)**, **Location (30%)**, and **Shared Keywords (+20%)** to surface high-confidence matches ($\ge 40\%$ in UI), and automatically sends SMTP email notifications when a new submission matches an active report ($\ge 65\%$).
* **Campus Heroes Leaderboard & Karma Points:** Awards **+50 Karma Points** and tier badges (*First Responder*, *Eagle Eye*, *Guardian of HITAM*) to finders upon every verified 4-digit PIN handover, spotlighting the top contributors on the Dashboard.
* **Shareable Noticeboard Posters & Personal Asset QR Stickers:** Generates downloadable high-contrast PNG posters (`720x920`) with embedded QR codes for sharing on WhatsApp groups and noticeboards, plus personal **Asset QR Stickers** (`#asset-USERID`) students can attach to calculators, laptops, or notebooks to receive instant email alerts without exposing their phone numbers.
* **Feedback & 5-Star Experience Rating System:** Built-in interactive 5-star rating and suggestion modal (General, Suggestion, Bug, UI) allowing students and guests to share feedback directly with system administrators.
* **Buffering Overlays, Skeleton Loaders & Live UTC Sync:** Displays a delayed glassmorphic buffering overlay, inline button spinners, and animated feed skeleton cards during network requests, with automatic **15-second live polling** (pauses when tab is hidden) and UTC-aligned timestamps across PHP and MySQL.
* **Natural Search, QR Sharing & Dual Themes:** Search using everyday phrases (e.g., *"Black calculator in Library"*) or `key:value` filters (`item:`, `color:`, `location:`, `type:`, `status:`), sort by Newest/Oldest/Title A–Z, generate shareable QR codes for any item, switch between Grid/List views, and toggle between **Majestic Gold** and **Imperial Indigo** themes.
* **Interactive Media, iPhone HEIC Conversion & 7-Day Auto-Purge:** Drag-and-drop or camera-capture image uploads (`JPG`, `PNG`, `WEBP`, `GIF`, `HEIC`/`HEIF`) up to **8 MB**, with automatic client-side `heic2any` conversion and WebP compression (max 1280px), a full-screen zoom/pan/rotate lightbox viewer (with `+`, `-`, `R`, `0`, `ESC` shortcuts), and automatic image deletion 7 days after an item is claimed.

## 🛠️ Tech Stack

* **Frontend:** HTML5, Custom CSS3 (CSS Variables, Responsive Grid/Flexbox, Dual Themes), Vanilla JavaScript (ES6+ Fetch API, Canvas API), Lucide Icons (`0.460.0`), QRCode.js (`1.0.0`), `heic2any` (`0.0.4`)
* **Backend:** PHP 8+ (RESTful JSON API with `HttpOnly`/`SameSite=Lax` sessions, CSRF token protection, and native TLS/STARTTLS SMTP socket delivery)
* **Database:** MySQL / MariaDB (`PDO` with native prepared statements and automatic schema migration for Karma columns and the `feedback` table)

## 📂 Project Structure

```text
reclaimx/
├── index.html              # Single-page responsive frontend UI, poster/QR generators & client logic
├── api.php                 # Hardened REST API (Auth, OTP, Blind Claims, Handover PINs, Karma, Smart Alerts)
├── assets/
│   └── logo.png            # Site icon & favicon (served from /assets/ to avoid root 403 rules on InfinityFree)
├── sitemap.xml             # Search engine sitemap
├── config.example.php      # Safe template for DB, Admin Secret, and SMTP constants
├── config.php              # Real DB, Admin Secret, and SMTP credentials (ignored in Git)
├── schema.sql              # MySQL database schema (users, items, and claims tables)
├── .htaccess               # Forces HTTPS, disables directory browsing, and blocks direct config.php access
├── uploads/                # User-uploaded item images (ignored in Git)
│   ├── .htaccess           # Disables PHP/script execution inside uploads/
│   └── .gitkeep            # Preserves directory structure in Git
└── .gitignore              # Excludes config.php, uploaded photos, and IDE files
```

## 🔌 API Endpoints (`api.php`)

All state-changing requests (`POST`, `PUT`, `DELETE`) require the `X-CSRF-Token` header returned by `api.php?action=me` or `login`.

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `api.php?action=me` | Public | Returns current session user, Karma stats, and CSRF token |
| `POST` | `api.php?action=verify_admin_code` | Public | Validates `ADMIN_SECRET` for personal-email admin signup |
| `POST` | `api.php?action=send_otp` | Public | Sends 6-digit OTP via SMTP (`90s` rate-limit cooldown) |
| `POST` | `api.php?action=register` | Public | Creates account after OTP verification |
| `POST` | `api.php?action=login` / `logout` | Public / User | Manages session lifecycle and rotates CSRF token |
| `POST` | `api.php?action=reset_password_otp` | Public | Resets password using a verified 6-digit OTP |
| `GET` | `api.php` | Public | Lists items (masks PII for guests, auto-purges 7-day resolved images) |
| `POST` | `api.php` | User | Creates a lost/found report, handles image upload, triggers Smart Match & Asset QR emails |
| `PUT` | `api.php` | Owner / Admin | Marks a lost item (or admin override) as resolved |
| `DELETE` | `api.php` | Owner / Admin | Deletes a report and its stored image |
| `POST` | `api.php?action=submit_claim` | User | Submits blind ownership verification answer and emails finder |
| `PUT` | `api.php?action=review_claim` | Finder / Admin | Approves (generates 4-digit Handover PIN) or rejects a claim |
| `PUT` | `api.php?action=verify_handover` | Finder / Admin | Verifies 4-digit PIN, resolves item, awards **+50 Karma** |
| `GET` | `api.php?action=leaderboard` | Public | Returns top 5 Campus Heroes by Karma points |
| `POST` | `api.php?action=submit_feedback` | Public | Submits 5-star rating and feedback/suggestion |
| `GET` | `api.php?action=users` | Admin | Lists registered users and Karma stats |
| `PUT` | `api.php?action=update_user_role` | Admin | Promotes or demotes a user (`user` / `admin`) |
| `GET` | `api.php?action=audit_claims` | Admin | Views last 200 claims with IP addresses and rejection counts |
| `GET` / `PUT` / `DELETE` | `api.php?action=feedback_list` / `update_feedback` / `delete_feedback` | Admin | Manages submitted feedback entries |

## 🚀 Local Setup (XAMPP)

1. **Clone the repository** into your XAMPP `htdocs` folder:
   ```bash
   cd C:\xampp\htdocs
   git clone https://github.com/pandarabinarayan313-debug/ReclaimX.git reclaimx
   ```
2. **Start Services:** Open the **XAMPP Control Panel** and start **Apache** and **MySQL**.
3. **Import the Database:**
   * Open `http://localhost/phpmyadmin/`
   * Run or import `schema.sql` to create `reclaimx_db` along with the `users`, `items`, and `claims` tables.
   * *Note:* The `karma_points` and `reunited_count` columns on `users`, plus the `feedback` table, are auto-created by `api.php` on first run.
4. **Configure `config.php`:**
   Copy `config.example.php` to `config.php` and fill in your local database, admin secret, campus domain, and Gmail SMTP credentials (requires 2-Step Verification + a 16-character App Password):
   ```php
   <?php
   define('DB_HOST', 'localhost');
   define('DB_NAME', 'reclaimx_db');
   define('DB_USER', 'root');
   define('DB_PASS', '');

   define('ADMIN_SECRET', 'your-secret-admin-code');
   define('CAMPUS_DOMAIN', '@hitam.org');

   define('SMTP_HOST', 'smtp.gmail.com');
   define('SMTP_PORT', 587);
   define('SMTP_USER', 'your-sender-email@gmail.com');
   define('SMTP_PASS', 'your-16-char-app-password');
   define('SMTP_FROM_NAME', 'ReclaimX Campus Portal');
   ```
5. **Launch the App:** Visit `http://localhost/reclaimx/` in your browser.

## 🌐 Production Deployment (InfinityFree)

1. Create a MySQL database in your InfinityFree control panel and import `schema.sql` via phpMyAdmin.
2. Create `config.php` locally with your InfinityFree MySQL credentials, a strong `ADMIN_SECRET`, and your Gmail SMTP credentials (port `587` with `STARTTLS` — InfinityFree blocks ports `25` and `465`).
3. Upload `index.html`, `api.php`, `sitemap.xml`, `config.php`, `.htaccess`, `assets/logo.png`, and `uploads/.htaccess` into your site's `htdocs/` directory.
4. *(Recommended)* Add the following rules below `# END InfinityFree Managed Code` in your root `.htaccess` to prevent directory browsing and direct access to `config.php`:
   ```apache
   Options -Indexes
   <Files "config.php">
       Require all denied
   </Files>
   ```
5. Keep `assets/logo.png` inside the `/assets/` subfolder to avoid InfinityFree root-level 403 Forbidden errors on standalone PNGs, and keep `sitemap.xml` in the root `htdocs/` directory.

## 🔒 Security & Git Hygiene

* **SQL Injection Protection:** All database queries use `PDO` with `ATTR_EMULATE_PREPARES => false` and parameterized statements.
* **XSS & CSP Hardening:** User-submitted values are HTML-escaped before DOM insertion, image URLs are sanitized, and a Content Security Policy restricts external script/resource origins.
* **CSRF & Session Security:** State-changing requests (`POST`, `PUT`, `DELETE`) require a session-bound `X-CSRF-Token` header alongside `HttpOnly` and `SameSite=Lax` cookies.
* **Upload Defense-in-Depth:** Uploaded files are capped at 8 MB, verified via `finfo_file()` MIME inspection, renamed with cryptographically random filenames, locked down against execution via `uploads/.htaccess`, and auto-purged 7 days after claim resolution.
* **Secret Isolation:** `config.php` is listed in `.gitignore` so production database, admin, and SMTP credentials never reach GitHub.

## 👥 Credits

Developed with ❤️ by **Team InfernoX**