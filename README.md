# 🛡️ ReclaimX — Cloud Campus Belongings Portal

ReclaimX is a full-stack campus lost-and-found web portal designed to help students and administrators report, track, and reunite misplaced belongings in real time.

## ✨ Key Features

* **OTP Email Verification & 90s Cooldown:** Secures account registration and password resets using 10-minute expiring 6-digit one-time passcodes over SMTP, protected by a 1m 30s resend cooldown timer on both the frontend and backend.

* **Campus Domain & Admin Passcode Access Control:** Restricts standard student accounts to institutional email addresses (`@hitam.org`), while allowing authorized administrators to unlock personal email registration via a timing-safe Admin Passcode check.

* **Blind Ownership Verification & 4-Digit Handover PINs:** Finders can attach hidden verification questions to found items. Claimants submit proof of ownership, and once approved, receive a 4-digit Handover PIN to verify in-person pickup on campus.

* **Role-Based Access Control (RBAC) & PII Privacy:**

  * **Guests:** Browse live lost/found items and public details while reporter emails and phone numbers remain masked.

  * **Registered Users:** File lost/found reports with client-side WebP compression, manage outgoing/incoming ownership claims, and mark items as claimed.

  * **System Admins:** Promote/demote users in the Admin Directory, audit claim logs (with repeated-rejection spam flags), resolve matched pairs, review user feedback, and export filtered records to CSV.

* **Smart Attribute Cross-Matcher & Instant SMTP Alerts:** Automatically calculates weighted similarity scores across **Item Type (40%)**, **Color (30%)**, **Location (30%)**, and **Shared Keywords (+20%)** to surface high-confidence lost-and-found matches, and automatically sends SMTP email notifications when a new submission matches an active report ($\ge 65\%$).

* **Campus Heroes Leaderboard & Karma Points:** Awards **+50 Karma Points** and tier badges (*First Responder*, *Eagle Eye*, *Guardian of HITAM*) to finders upon every verified 4-digit PIN handover, spotlighting top contributors on the Dashboard.

* **Shareable Noticeboard Posters & Personal Asset QR Stickers:** Generates downloadable high-contrast PNG posters with embedded QR codes for sharing on WhatsApp groups and noticeboards, plus personal **Asset QR Stickers** (`#asset-USERID`) students can attach to calculators, laptops, or notebooks to receive instant alerts without exposing their phone numbers.

* **Feedback & 5-Star Experience Rating System:** Built-in interactive 5-star rating and suggestion modal allowing students to share feedback directly with system administrators.

* **Buffering Overlays, Skeleton Loaders & Live UTC Sync:** Displays a delayed glassmorphic buffering overlay, inline button spinners, and animated feed skeleton cards during network requests, with UTC-aligned timestamps across PHP and MySQL.

* **Natural Search, QR Sharing & Dual Themes:** Search using everyday phrases or `key:value` filters, generate shareable QR codes for any item, switch between Grid/List views, and toggle between **Majestic Gold** and **Imperial Indigo** themes.

* **Interactive Media, Lightbox & 7-Day Auto-Purge:** Drag-and-drop or camera-capture image uploads (`JPG`, `PNG`, `WEBP`, `GIF`) with automatic WebP compression, a full-screen zoom/rotate lightbox viewer, and automatic image deletion 7 days after an item is claimed.

## 🛠️ Tech Stack

* **Frontend:** HTML5, Custom CSS3 (CSS Variables + Responsive Grid/Flexbox), Vanilla JavaScript (ES6+ Fetch API), Lucide Icons, QRCode.js

* **Backend:** PHP 8+ (RESTful JSON API with `HttpOnly`/`SameSite` sessions, CSRF token protection, and native TLS/STARTTLS SMTP delivery)

* **Database:** MySQL / MariaDB (`PDO` with native prepared statements and automatic schema enhancement)

## 📂 Project Structure

```text
reclaimx/
├── index.html              # Single-page responsive frontend UI, poster/QR generators & client logic
├── api.php                 # Hardened REST API (Auth, OTP, Blind Claims, Handover PINs, Karma, Smart Alerts)
├── logo.png                # Site icon & favicon
├── sitemap.xml             # Search engine sitemap
├── config.example.php      # Safe template for DB, Admin Secret, and SMTP constants
├── config.php              # Real DB, Admin Secret, and SMTP credentials (ignored in Git)
├── schema.sql              # MySQL database schema (users, items, and claims tables)
├── uploads/                # User-uploaded item images (ignored in Git)
│   ├── .htaccess           # Disables PHP/script execution inside uploads/
│   └── .gitkeep            # Preserves directory structure in Git
└── .gitignore              # Excludes config.php, uploaded photos, and IDE files
```

## 🚀 Local Setup (XAMPP)

1. **Clone the repository** into your XAMPP `htdocs` folder:

   ```bash
   cd C:\xampp\htdocs
   git clone https://github.com/pandarabinarayan313-debug/ReclaimX.git reclaimx
   ```

2. **Start Services:** Open the **XAMPP Control Panel** and start **Apache** and **MySQL**.

3. **Import the Database:**

   * Open `http://localhost/phpmyadmin/`

   * Run or import `schema.sql` to create `reclaimx_db` along with the `users`, `items`, and `claims` tables (additional Karma columns and the `feedback` table are auto-created by `api.php` on first run).

4. **Configure `config.php`:**
   Copy `config.example.php` to `config.php` and fill in your local database and SMTP credentials:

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

2. Create `config.php` locally with your InfinityFree MySQL credentials, a strong `ADMIN_SECRET`, and your external SMTP credentials.

3. Upload `index.html`, `api.php`, `logo.png`, `sitemap.xml`, `config.php`, and `uploads/.htaccess` into your site's `htdocs/` directory.

## 🔒 Security & Git Hygiene

* **SQL Injection Protection:** All database queries use `PDO` with `ATTR_EMULATE_PREPARES => false` and parameterized statements.

* **XSS & CSP Hardening:** User-submitted values are HTML-escaped before DOM insertion, image URLs are sanitized, and a Content Security Policy restricts external script/resource origins.

* **CSRF & Session Security:** State-changing requests (`POST`, `PUT`, `DELETE`) require a session-bound `X-CSRF-Token` header alongside `HttpOnly` and `SameSite=Lax` cookies.

* **Upload Defense-in-Depth:** Uploaded files are verified via `finfo_file()` MIME inspection, renamed with cryptographically random filenames, locked down against execution via `uploads/.htaccess`, and auto-purged 7 days after claim resolution.

* **Secret Isolation:** `config.php` is listed in `.gitignore` so production database, admin, and SMTP credentials never reach GitHub.

## 👥 Credits

Developed by **Team InfernoX**