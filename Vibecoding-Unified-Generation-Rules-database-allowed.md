# Vibecoding — Unified Generation Rules (database allowed)

**Status:** proposal. This is a variant of the WebForge AI unified rules (baseline: multi-user build MU-13.2) that allows a relational database alongside JSON files.

How to read this document:

- **🆕** = new compared to the current prompts (includes the security proposal: XSS, CSRF, login, uploads, mail).
- **🗄️** = added or changed to allow databases.
- **[P]** = the platform already enforces it with a deterministic check, outside the prompts.
- **[L]** = implemented by the standard library `api/_lib.php`. **[L+]** = must be added to the library for this variant.

---

## 1. Scoping

1. 🗄️ **Fixed stack.** The technology is mandatory and not negotiable:
   - plain HTML5, CSS3 and vanilla JavaScript in the browser;
   - PHP 8 without frameworks on the server;
   - data stored in **JSON files OR a relational database through PDO**: SQLite (default) or MySQL/MariaDB;
   - PHP `mail()` for e-mails.
2. 🗄️ **Excluded technology.** Never plan:
   - frameworks and libraries: React, Next.js, Vue, Angular, TypeScript, Tailwind, Bootstrap, jQuery, GSAP, Framer Motion;
   - Node.js, npm or build tools, Composer packages;
   - ORMs and query builders (Eloquent, Doctrine, RedBean…), NoSQL servers (MongoDB, Redis), PostgreSQL-only features, hosted databases or BaaS (Firebase, Supabase);
   - headless CMSs, third-party e-mail services or any other external service.
3. 🗄️ **Choosing the storage.** The plan states the storage and why:
   - **JSON files** for small, mostly read-only data: settings, a few dozen records, a single editor, no relations.
   - **SQLite** (default when a database is needed) for real records: relations between entities, filters or search, more than about 500 records, several users writing, counters, history, ordering, pagination.
   - **MySQL/MariaDB** only if the user asked for it or explicitly said the hosting provides it.
   - Never mix two storages for the same entity. Settings and secrets may stay in JSON while records live in the database.
4. **Animations.** 3D and perspective effects use CSS transitions, keyframes, `transform`/`perspective` and small vanilla JS (`IntersectionObserver`).
5. **Feature cap.** At most 8 key features; fewer is better.
   - Every feature the user explicitly requested is guaranteed and listed first, in the user's own terms.
   - To stay within the limit, drop or merge only the generator's own proposals. **[P]**
6. **Minimal scope.** Only what the request really needs. Keep pages, components, data models and the API contract minimal; a landing page is ONE page and needs no database.
7. **No unrequested features.** Admin areas, passwords, logins and owner-only settings appear only if the user asked for them; never add one on your own initiative.
8. **Interview answers** are part of the request: any feature asked for in an answer is user-requested.
9. **Interview questions** never cover technology, frameworks, hosting or databases.
10. 🆕 **Declared data sensitivity.** The plan states whether the app stores personal data (names, e-mails, phone numbers, messages). If it does, it lists:
    - which fields are stored;
    - who can read them;
    - how they can be deleted.
11. 🆕 **File uploads only on request.** Uploads are planned only if the user asked for them; the plan then states the allowed types and the maximum size. File contents are never stored as BLOBs in the database: only their metadata.
12. 🗄️ **Data model in the plan.** When a database is used, the plan contains a `dataModels` section with, for each table:
    - name (plural, snake_case);
    - columns with type, NOT NULL, default;
    - primary key;
    - foreign keys with their ON DELETE behaviour;
    - unique constraints and indexes needed by the planned queries.

---

## 2. Frontend

1. **Real code.** Complete, functional code, with no placeholders and no "add your code here".
2. **HTML structure.** Full HTML5 document with semantic markup, SEO meta tags and Open Graph tags.
3. **No inline code.** No inline `<style>` and no inline `<script>`. Link `css/styles.css` and `js/main.js` with cache busting.
4. **Attributes.** `title` on every link and `alt` on every image.
5. **Stable ids.** Every id and name in the HTML is a contract the backend relies on: keep them explicit and stable.
6. **CSS layout.** Desktop first, with breakpoints at 1280, 768 and 428 px. Prefer Flexbox for page layout.
7. **CSS coverage.**
   - Style only selectors that exist in the HTML, including child and cooperative elements: form controls, `li`, table cells, `summary`/`details`, `label`/`input`, `select`/`option`.
   - Every class used in the HTML gets a rule. **[P]**
8. **Server calls.**
   - JavaScript talks to the server ONLY through the endpoints of the API contract: exact file names, actions, params and body fields.
   - Every call uses `cache: 'no-store'`.
9. **Responses and errors.**
   - Read the payload from `res.data`.
   - When `ok` is false, show `res.error`.
   - Handle network errors.
10. **Success messages.** Show one ("Saved", "Verified"…) ONLY after checking `ok`; on failure show the server's error.
11. **Ids in JavaScript.** Use exactly the ids present in the HTML. **[P]**
12. **Paths.** Always relative, never with a leading slash; `url()` in CSS is relative to the CSS file.
13. **Images.** Use only `images/<name>.svg` placeholders with a descriptive `alt`; never invent image files. **[P]**
14. **Icons and CDN links.** Only Font Awesome 6 Free icons, and never `integrity="..."` attributes on CDN links. **[P]**
15. **Admin flow.** When an admin exists: call its `status` first; show "create admin password" when it is not initialized, otherwise the login form.
16. 🆕 **Visible state.** Every CSS rule that hides content until a state class is added must use a class that the JavaScript really adds. The first view must be visible at load without user action. **[P]**
17. 🆕 **Loading, empty and error states** for every list fetched from the server.
18. 🆕 **Double submission.** Disable a submit button while its request is in flight.
19. 🗄️ **Pagination and search.** Lists backed by a database never load everything:
    - request pages with `page` and `limit` (or `cursor`) and show "Load more" or page controls;
    - search and filter fields are sent to the server (debounced, about 300 ms), never filtered on the full dataset in the browser.
20. 🗄️ **Conflict feedback.** When the server answers 409 (duplicate or edited by someone else), show a clear message and reload the record instead of overwriting it.

---

## 3. Backend

1. **File structure.** Every endpoint is a REAL file `api/<name>.php`.
   - Never REST paths, never `PATH_INFO`.
   - No URL rewriting and no `.htaccess` routing.
2. **Requests.**
   - The operation is chosen with `?action=<name>`, and an action name is ONE word.
   - Reads use GET; every write uses POST with a JSON body.
   - The id travels as `?id=` on GET and as `"id"` in the body on POST.
3. **Responses.** Every answer is JSON:
   - success: `{"ok":true,"data":...}`; list actions return `{"ok":true,"data":{"items":[...],"total":N,"page":P,"limit":L}}` 🗄️;
   - failure: `{"ok":false,"error":"..."}` with a 4xx or 5xx status.
4. **Unknown actions.** A missing or unknown action answers `400 Unknown action.`
5. **GET never writes.**
6. **Library first.**
   - Every PHP file starts with `<?php` and `require_once __DIR__ . '/_lib.php';`.
   - Never rewrite the library, never redeclare one of its functions.
7. **PHP safety.**
   - Never write `declare(strict_types=1)`.
   - Never declare the same function twice; give your own helpers a file-specific prefix.
   - Print nothing before the JSON answer, and put no closing `?>` at the end of the file.
8. **Every input is validated and sanitized** (`clean_str` with a length limit).
9. **CORS and sessions.** Same-origin only: no CORS headers. No sessions unless the plan requires a login.
10. 🆕 **Type and range validation.** Numbers are numeric and within bounds, dates parse, e-mails pass `filter_var(FILTER_VALIDATE_EMAIL)`, enums belong to their allowed set. Reject invalid input with 400 and a clear message.
11. 🆕 **Size limits.** Every free-text field has an explicit maximum length, matching the column size in the database 🗄️. Reject oversized requests with 413 or 400.
12. 🆕 **Errors in production.** Never expose stack traces, SQL text, file paths or PHP warnings. Log server-side and answer with a generic message.

### 3.1 JSON storage (when the plan chose JSON)

13. Collections live in `data/<name>.json` as a plain array of objects, each with a string `"id"`; a single object uses `load_json`/`save_json`.
14. Persistence goes only through `load_list()`/`save_list()` or `load_json()`/`save_json()`, which write atomically with a lock. **[L]** New ids come from `new_id()`.

### 3.2 🗄️ Database storage (when the plan chose a database)

15. **One connection helper.** Use only `db()` from the library **[L+]**. It returns a shared PDO instance configured with:
    - `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION`;
    - `PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC`;
    - `PDO::ATTR_EMULATE_PREPARES => false`;
    - SQLite: `PRAGMA foreign_keys = ON`, `PRAGMA journal_mode = WAL`, `PRAGMA busy_timeout = 5000`;
    - MySQL/MariaDB: charset `utf8mb4`, collation `utf8mb4_unicode_ci`, `sql_mode` STRICT_ALL_TABLES.

    Never call `new PDO`, `mysqli_*` or `sqlite_*` anywhere else.
16. **Connection settings in one place.** Driver, DSN, user and password come from `api/db_config.php` (constants), never hard-coded in endpoints.
    - SQLite file: `data/app.sqlite`, inside the closed `data/` folder.
    - MySQL credentials are never committed with real values: the file ships with placeholders and the documentation explains how to fill them.
17. **Prepared statements only.** Every query that contains a value goes through `db_query($sql, $params)` / `db_one()` / `db_all()` / `db_exec()` **[L+]**, with `?` or `:name` placeholders.
    - Never concatenate or interpolate a variable into SQL.
    - Identifiers (table, column, ORDER BY field, direction) cannot be placeholders: pick them from a hard-coded whitelist array, never from raw input.
    - `LIMIT`/`OFFSET` are cast to int and bounded (limit 1–100, default 20).
18. **Schema as code: migrations.**
    - The schema lives in `api/migrations/NNN_description.sql` files (001, 002…), applied in order by `db_migrate()` **[L+]**, which records applied versions in a `schema_migrations` table.
    - Migrations are only additive or explicitly data-preserving; never `DROP TABLE` or `DROP COLUMN` on existing data without a migration that copies it first.
    - SQL in migrations must work on the chosen driver; prefer the portable subset (INTEGER, TEXT, VARCHAR(n), REAL/DECIMAL, CHAR(36), timestamps as ISO TEXT or DATETIME).
19. **Installation.** `api/install.php` runs the migrations and inserts the seed data **once**.
    - It works only while the database is empty or not yet installed, and then refuses with 403.
    - If an admin exists, any later migration run requires the admin session.
    - Endpoints never create tables on the fly.
20. **Table design.**
    - Every table has a primary key: `id` as INTEGER AUTOINCREMENT, or a random string from `new_id()` when ids are exposed in URLs.
    - Every table has `created_at` and `updated_at` (UTC, ISO 8601), set by the server, never by the client.
    - Relations use real foreign keys with an explicit `ON DELETE` (CASCADE, RESTRICT or SET NULL), chosen in the plan.
    - Uniqueness is enforced by UNIQUE constraints, not only by code; a constraint violation answers 409.
    - Every column used in WHERE, JOIN or ORDER BY by a planned query has an index.
    - Money is stored as integer cents (or DECIMAL), never as float.
21. **Transactions.** Every action that writes more than one row or table runs inside `db_tx(function () { ... })` **[L+]**, which commits or rolls back as a whole. No partial writes.
22. **Concurrency.**
    - Counters and stock use atomic SQL (`UPDATE ... SET qty = qty - 1 WHERE id = ? AND qty > 0`) and check the affected row count.
    - When two people can edit the same record, use an `updated_at` (or `version`) check in the UPDATE and answer 409 if no row was updated.
23. **Reads.**
    - Select only the needed columns; never `SELECT *` in endpoints returning data to the browser.
    - No N+1 queries: load related data with a JOIN or one `IN (...)` query built from placeholders.
    - Lists are always paginated and return `total`.
24. **Deletes.** Hard delete by default. Use soft delete (`deleted_at`) only when the plan requires history or an undo; every read then filters it.
25. **Seed data.**
    - 2–3 realistic rows per table, inserted by `install.php` in a transaction, in foreign-key order.
    - Cross-references use ids that exist.
    - Dates in ISO format.
    - Never credentials.
26. **Mapping to the contract.** Column names (snake_case) are mapped to the contract's field names explicitly in one function per entity; the API never leaks internal columns (password hashes, tokens, `deleted_at`).

---

## 4. Verification and Testing

1. **Check against the plan.** Before finalizing a file, check it against the Strategic Plan: implement in full anything missing, stubbed or incomplete.
2. **Wiring.** Every `fetch()` must target a contract file and action exactly. Every endpoint must handle the actions, params and body fields the frontend sends, and answer with the keys it reads.
3. **Targeted fixes.** When an automatic check reports problems, fix ONLY those problems and keep everything else exactly as it is.
4. **Missing ids.** Use the HTML element that plays that role, otherwise create it from JavaScript inside the right container; never change the HTML for this.
5. **Unchanged files.** A file that already satisfies the plan is output unchanged.
6. **Platform checks before delivery [P]:**
   - PHP syntax and compile errors;
   - URL → real file;
   - actions and methods handled;
   - JSON body read;
   - valid data files and seed references;
   - no credentials in seed data;
   - undefined functions;
   - JS ids missing from the HTML;
   - requested features missing from the plan;
   - hidden default view;
   - unreachable CSS state classes;
   - outdated server library;
   - truncated outputs rejected.
7. 🗄️ **Database checks to add to the platform [P+]**, at zero tokens:
   - every migration runs cleanly on a fresh temporary SQLite database;
   - every table and column used in PHP SQL strings exists in the migrations;
   - no SQL string built with `.` concatenation or `"$var"` interpolation of a variable that is not a whitelisted identifier;
   - no `new PDO` / `mysqli_` outside the library;
   - every FK column has an index;
   - seed rows insert without constraint errors;
   - contract fields ↔ column mapping complete.
8. 🆕 **Self-test file.** Every project with a backend ships `tests/smoke.php`, run by the owner from the browser and protected by the admin session when one exists. For every contract endpoint it calls:
   - one valid request, expecting `ok:true` and the documented keys;
   - one invalid request, expecting `ok:false` with a 4xx status.

   🗄️ It runs against a **temporary copy** of the database (a copied SQLite file, or a transaction rolled back at the end for MySQL) and never modifies real data. It prints a PASS/FAIL table.
9. 🆕 **Acceptance checklist.** The project documentation contains one line per user-requested feature: "do X → expect Y".
10. 🆕 **Edge cases.** Every endpoint handles:
    - an empty table;
    - a missing id (404);
    - a duplicate (409);
    - a malformed JSON body (400);
    - 🗄️ a page beyond the end (empty `items`, correct `total`);
    - 🗄️ a delete blocked by a foreign key (409 with a clear message).

---

## 5. Security

### 5.1 Already in place

1. **Secrets** (API keys, passwords) are stored server-side only and NEVER returned to the browser; `secret_status()` gives only "configured" and the last 4 characters.
2. **No credentials in seed data.** Admin, user and account data start empty. **[P]**
3. **Admin and login.**
   - Use only the library helpers; never custom `$_SESSION` keys or `session_start()`.
   - Protected actions call `admin_required()` first.
   - Passwords are hashed with `password_hash`; the session id is regenerated at login. **[L]**
4. **Session cookie:** HttpOnly, SameSite=Lax, Secure on HTTPS, scoped to the project folder. **[L]**
5. **`data/` is closed to the web** with `.htaccess`. **[P]**

### 5.2 🗄️ SQL injection and database security

6. **Prepared statements for every value**, always, including values that "look safe" (ids, numbers, values read back from the database).
7. **Whitelisted identifiers.** Sort fields, sort directions, table and column names chosen by the user come only from a hard-coded whitelist.
8. **LIKE searches** escape `%`, `_` and `\` in the user's term and use `ESCAPE '\'`; the term length is limited (e.g. 100 characters).
9. **Least privilege (MySQL).** The documentation tells the owner to create a dedicated database user with only `SELECT, INSERT, UPDATE, DELETE` (plus `CREATE, ALTER, INDEX` during install), never root.
10. **Database file protection (SQLite).**
    - `app.sqlite`, its `-wal`/`-shm` files and backups live only in `data/`, closed by `.htaccess` and `index.php`.
    - Never in the web root, never with a guessable public URL.
11. **No database errors to the client.** PDO exceptions are caught by the library, logged to `data/logs/` (closed), and answered with a generic 500 message.
12. **Credentials file.** `api/db_config.php` is PHP (never `.json`, `.ini` or `.env` in a public folder), outputs nothing and is never served as text.
13. **Sensitive columns.**
    - Password hashes, tokens and secret values are never selected by list or read endpoints.
    - Secrets stored in the database (e.g. third-party API keys) are kept in a dedicated settings table and treated exactly like JSON secrets (never returned, only `secret_status()`).

### 5.3 🆕 XSS — Cross-Site Scripting

14. **Text by default.** Any value from the user, the server, the database, the URL or `localStorage` is inserted with `textContent`, `setAttribute` or `createElement`, never with `innerHTML`, `outerHTML`, `insertAdjacentHTML` or `document.write`.
15. **Escaping when HTML is unavoidable.** Escape every value with one shared `escapeHtml()` helper (`& < > " '`). Template literals that interpolate data into markup are forbidden without it.
16. **No dynamic code.** No `eval`, no `new Function`, no `setTimeout` with a string; no inline event handlers generated from data.
17. **Safe URLs.** Accept only `http:`, `https:`, `mailto:` and relative paths; reject `javascript:`. External links in a new tab use `rel="noopener noreferrer"`.
18. **Server-side encoding.** Every string PHP outputs inside HTML goes through `htmlspecialchars($v, ENT_QUOTES, 'UTF-8')`.
19. **Stored data is untrusted.** Values read from the database are escaped on output exactly like fresh input (stored XSS).
20. **Chatbot and AI output** is rendered as text, or through a minimal markdown renderer that escapes HTML first.

### 5.4 🆕 CSRF — Cross-Site Request Forgery

21. **Origin check.** Every POST is accepted only when `Origin` (or `Referer` when `Origin` is missing) matches the app's own host; otherwise 403. It is implemented once in the library and applied automatically. **[L+]**
22. **JSON only for writes.** Protected writes accept only `Content-Type: application/json`; form-encoded bodies get 415.
23. **CSRF token for admin areas.** `status` returns a per-session `csrfToken`; the frontend sends it in `X-CSRF-Token` on every POST; protected actions verify it with `hash_equals`.
24. **No writes over GET**, including "logout" and "delete" links.

### 5.5 🆕 Login and brute-force protection

25. **Attempt limit.** After 5 failed attempts within 15 minutes from the same IP, further attempts are refused for 15 minutes with 429. Attempts are stored in a `login_attempts` table 🗄️ (or `data/login_attempts.json` with JSON storage) and pruned automatically.
26. **Constant delay** (about 0.5 s) and the same generic message for every failure: "Invalid credentials".
27. **Password policy.** Minimum 10 characters; reject passwords equal to the app name, the username or "password".
28. **Session lifetime.** Expiry after 8 hours of inactivity and 24 hours in total; logout destroys the session and its cookie.
29. **Password change** requires the current password and regenerates the session id.
30. **No password recovery by default.** If the user asked for it:
    - reset tokens are random (`random_bytes(32)`);
    - only their hash is stored, in a table with expiry (30 minutes);
    - they are single-use and sent by e-mail.
31. 🗄️ **Multi-user apps (only if requested).**
    - Users live in a `users` table with a unique, lower-cased e-mail and `password_hash`.
    - Every query on user-owned data filters by the session's `user_id` (`WHERE id = ? AND user_id = ?`), never by an id sent from the client alone; another user's id answers 404.
    - Roles are a fixed enum checked on the server for every protected action.

### 5.6 🆕 File uploads (only when the user asked for them)

32. **Whitelist** of extensions AND MIME types verified with `finfo_file`.
    - Images: jpg, png, webp, gif.
    - Documents: pdf.
    - Never svg, html, php, phtml, phar, js or any executable or scriptable type.
33. **Size limit.** 5 MB per file unless the user asked otherwise; check `size` and the upload error code.
34. **Renaming.** Store the file under a server-generated name; never use the client's file name in the path. 🗄️ The original name, MIME type, size and owner go in an `uploads` table.
35. **Storage location.**
    - Public uploads go to `uploads/`, with an `.htaccess` that disables script execution.
    - Private uploads go under `data/`, served by a PHP endpoint that checks permissions.
36. **Images re-encoded** with GD when available, which strips metadata and embedded payloads.
37. **Quotas** per record and per folder; 413 when exceeded.

### 5.7 🆕 E-mail (PHP `mail()`)

38. **Header injection.** Reject `\r` or `\n` in every header value; validate addresses with `FILTER_VALIDATE_EMAIL`.
39. **Fixed sender.** `From` is a fixed site address from a config constant; the visitor's address goes only in `Reply-To`, after validation.
40. **Fixed recipients.** They are set server-side; the request can never choose them.
41. **Safe body.** Plain text (`text/plain; charset=UTF-8`); when HTML is required, escape every value.
42. **Anti-spam.** A honeypot field, a minimum fill time (3 s) and a per-IP limit of 5 sends per hour (429); with a database, sends are counted in a table 🗄️.
43. **Check the result.** `mail()` returning false answers `ok:false`, never a fake "Sent".

### 5.8 🆕 General hardening

44. **Security headers** on every response: `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin`, `X-Frame-Options: SAMEORIGIN`. **[L+]**
45. **No secrets in client code**, `localStorage` or `sessionStorage`; paid external APIs are called only from PHP.
46. **Protected outbound calls.** Timeout, maximum input length and per-IP rate limit; unless the user asked for a public bot, they require the admin session or a configurable access mode.
47. **Path traversal.** Never build a file path from user input without a strict whitelist (`^[a-z0-9_-]+$`).
48. **Least information.** Error messages never reveal whether a user, file or record exists beyond what the feature needs.

### 5.9 🗄️ Backup and data protection

49. **Backup action.** Apps with a database include an admin-only `api/backup.php`:
    - SQLite: a consistent copy via `VACUUM INTO` (or the online backup through a copy with the database locked);
    - MySQL: an SQL dump of the app's tables.

    It is downloadable by the admin, and copies are stored in `data/backups/` with a retention of the last 7.
50. **Export.** When personal data is stored, the admin can export it (CSV or JSON) and delete a person's records (data-subject request).

---

## 6. Completeness

1. **The plan is a checklist, not inspiration.** Every key feature, page, component and special requirement that belongs in a file MUST be present.
2. **Never drop an item silently.** If an item cannot be delivered in full, implement its smallest working version.
3. **Requested features are guaranteed.** Each appears in the plan; each that stores, sends or changes something has its endpoint(s) in the API contract. **[P]**
4. **Finalization fills the gaps.** Code the plan requires but the file lacks is added; the output may be longer than the input.
5. **Coverage fixes.** When features are reported missing, add them and their endpoints; drop or merge only the generator's own proposals.
6. 🆕 **Every feature is reachable** from the UI. Dead code with no entry point does not count as delivered.
7. 🆕 **Delivery note.** The documentation lists every requested feature with its status and every manual step after install.
8. 🗄️ **Database deliverables.** A project with a database always ships:
   - `api/db_config.php` (with placeholders for MySQL);
   - `api/migrations/*.sql`;
   - `api/install.php`;
   - `api/backup.php` (admin);
   - a schema section in the documentation: tables, columns, relations and indexes;
   - install instructions: create the database (MySQL), set permissions on `data/` (SQLite), open `install.php` once.
9. 🗄️ **Every entity has its full lifecycle.** Every table the plan defines is reachable by the operations the features need (create / read / update / delete as planned); no table without endpoints, no endpoint on a non-existent table.

---

## 7. Coherence

1. **One API contract binds everything.** One entry per operation; action = one word; params and body = plain field names.
2. **Same names everywhere.** Frontend and backend use exactly the contract's file names, action names, field names and response keys.
3. 🗄️ **Three-layer naming.**
   - Database: snake_case plural tables, snake_case columns.
   - Contract and JSON: the field names defined in the contract.
   - The mapping between them lives in one function per entity, and seed data, migrations, data models and contract all agree.
4. **Ids.** HTML ids are the single source of truth; JavaScript uses them as written and CSS styles what exists.
5. **Visual consistency.** The colour scheme and typography come from the plan; extra CSS reuses existing variables and breakpoints.
6. **Purpose kept.** Finalizing a file keeps its language and purpose unchanged.
7. **Output format.**
   - Code files: raw file content only, no markdown fences, no prose, no diff.
   - Structured outputs (plan, seed data, interview): ONE valid JSON object with exactly the requested shape and no extra keys.
   - 🗄️ Migration files: plain SQL only, one statement per `;`, no driver-specific commands outside the chosen driver.
8. 🆕 **One way to do each thing.**
   - JavaScript: one helper each for API calls, HTML escaping and error display.
   - PHP: one validation and response style; 🗄️ one data-access path (`db_*` helpers), no direct PDO calls in endpoints.
9. 🆕 **Consistent wording.** UI labels, error messages and documentation use the same names for the same features and entities.
10. 🗄️ **Time and encoding.** All timestamps are UTC ISO 8601 in storage and in the API, converted to local time only in the browser. All text is UTF-8 end to end (HTML meta, PHP headers, `utf8mb4` database).

---

## Appendix — Library helpers required by this variant **[L+]**

| Helper | Purpose |
|---|---|
| `db()` | Shared PDO with the safe options of 3.2 #15 (SQLite or MySQL from `db_config.php`) |
| `db_query($sql, $params)` | Prepared statement, returns the PDOStatement |
| `db_one($sql, $params)` / `db_all($sql, $params)` | One row or null / all rows |
| `db_exec($sql, $params)` | Returns the affected row count |
| `db_insert($table, $row)` | Insert with a whitelisted table and columns; returns the new id |
| `db_tx(callable $fn)` | Transaction with automatic commit or rollback |
| `db_migrate()` | Applies `api/migrations/*.sql` in order and records versions |
| `db_page($sql, $countSql, $params, $page, $limit)` | Bounded pagination returning `items`, `total`, `page`, `limit` |
| `like_escape($term)` | Escapes `% _ \` for LIKE searches |
| `require_same_origin()` | CSRF origin check, applied automatically to POST |
| `csrf_token()` / `csrf_verify()` | Per-session token for admin areas |
| `throttle($key, $max, $window)` | Generic rate limit (login, mail, AI calls), in the database or JSON |
| `send_security_headers()` | nosniff, Referrer-Policy, X-Frame-Options |

> Key principle: the more a rule can be enforced by the library or a platform check, the less it depends on the model remembering it. For databases this matters even more: one interpolated query is enough for an SQL injection, so `db_*` helpers plus a check against SQL concatenation must make the unsafe path harder than the safe one.