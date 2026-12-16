# WebForge AI — Unified Generation Rules


How to read this document:

- Rules marked **🆕** are new.
- Every other rule already exists in the current prompts, reworded without bot names and regrouped by topic.
- **[P]** marks a rule the platform already enforces deterministically, outside the prompts.
- **[L]** marks a rule implemented by the standard library `api/_lib.php`.

---

## 1. Scoping

1. **Fixed stack.** The technology is mandatory and not negotiable:
   - plain HTML5, CSS3 and vanilla JavaScript in the browser;
   - PHP 8 without frameworks on the server;
   - JSON files for all stored data;
   - PHP `mail()` for e-mails.
2. **Excluded technology.** Never plan:
   - frameworks and libraries: React, Next.js, Vue, Angular, TypeScript, Tailwind, Bootstrap, jQuery, GSAP, Framer Motion;
   - Node.js, npm or build tools;
   - SQL databases or ORMs, headless CMSs;
   - third-party e-mail services or any other external service.
3. **Animations.** 3D and perspective effects use CSS transitions, keyframes, `transform`/`perspective` and small vanilla JS (`IntersectionObserver`).
4. **Feature cap.** At most 10 key features; fewer is better.
   - Every feature the user explicitly requested is guaranteed and listed first, in the user's own terms.
   - To stay within the limit, drop or merge only the generator's own proposals. **[P]**
5. **Minimal scope.** Only what the request really needs. Keep pages, components, data models and the API contract minimal; a landing page is ONE page.
6. **No unrequested features.** Admin areas, passwords, logins and owner-only settings appear only if the user asked for them; never add one on your own initiative.
7. **Interview answers.** They are part of the request: any feature asked for in an answer is user-requested.
8. **Interview questions** never cover technology, frameworks, hosting or databases.
9. 🆕 **Declared data sensitivity.** The plan states whether the app stores personal data (names, e-mails, phone numbers, messages). If it does, it lists:
   - which fields are stored;
   - who can read them;
   - how they can be deleted.
10. 🆕 **File uploads only on request.** Uploads are planned only if the user asked for them. The plan then states the allowed types and the maximum size.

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
12. **Paths.**
    - Always relative, never with a leading slash.
    - `url()` in CSS is relative to the CSS file.
13. **Images.** Use only `images/<name>.svg` placeholders with a descriptive `alt`; never invent image files. **[P]**
14. **Icons and CDN links.** Only Font Awesome 6 Free icons, and never `integrity="..."` attributes on CDN links. **[P]**
15. **Admin flow.** When an admin exists:
    - call its `status` first;
    - show "create admin password" when it is not initialized, otherwise the login form.
16. 🆕 **Visible state.** Every CSS rule that hides content until a state class is added must use a class that the JavaScript really adds. The first view must be visible at load without user action. **[P]**
17. 🆕 **Loading and empty states.** Every list fetched from the server shows a loading state, an empty state and an error state.
18. 🆕 **Double submission.** Disable a submit button while its request is in flight.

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
   - success: `{"ok":true,"data":...}`;
   - failure: `{"ok":false,"error":"..."}` with a 4xx or 5xx status.
4. **Unknown actions.** A missing or unknown action answers `400 Unknown action.`
5. **Data storage.**
   - Collections live in `data/<name>.json` as a plain array of objects, each with a string `"id"`.
   - A single object uses `load_json`/`save_json`.
   - Persistence goes only through the library helpers, which write atomically with a lock. **[L]**
6. **GET never writes.**
7. **Library first.**
   - Every PHP file starts with `<?php` and `require_once __DIR__ . '/_lib.php';`.
   - Never rewrite the library.
   - Never redeclare one of its functions.
8. **PHP safety.**
   - Never write `declare(strict_types=1)`.
   - Never declare the same function twice; give your own helpers a file-specific prefix.
   - Print nothing before the JSON answer, and put no closing `?>` at the end of the file.
9. **Every input is validated and sanitized** (`clean_str` with a length limit). New ids come from `new_id()`.
10. **CORS and sessions.** Same-origin only: no CORS headers. No sessions unless the plan requires a login.
11. **Seed data.**
    - 2–3 realistic records per file.
    - Cross-references use ids that exist in the other files.
    - Dates in ISO format.
12. 🆕 **Type and range validation.**
    - Validate type and range, not only strings: numbers are numeric and within bounds, dates parse, e-mails pass `filter_var(FILTER_VALIDATE_EMAIL)`, enums belong to their allowed set.
    - Reject invalid input with 400 and a clear message.
13. 🆕 **Size limits.**
    - Every free-text field has an explicit maximum length.
    - Every collection has a sane maximum number of records per write. Reject oversized requests with 413 or 400.
14. 🆕 **Errors in production.** Never expose stack traces, file paths or PHP warnings. Log server-side and answer with a generic message. **[L]**, partially

---

## 4. Verification and Testing

1. **Check against the plan.** Before finalizing a file, check it against the Strategic Plan: implement in full anything missing, stubbed or incomplete.
2. **Wiring.** Every `fetch()` must target a contract file and action exactly. Every endpoint must handle the actions, params and body fields the frontend sends, and answer with the keys it reads.
3. **Targeted fixes.** When an automatic check reports problems, fix ONLY those problems and keep everything else exactly as it is (features, ids, style, comments).
4. **Missing ids.** When an id used by the JavaScript is missing from the HTML:
   - use the HTML element that plays that role;
   - otherwise create the element from JavaScript inside the right container;
   - never change the HTML for this.
5. **Unchanged files.** A file that already satisfies the plan is output unchanged.
6. **Platform checks before delivery [P]**, at zero tokens unless a fix is needed:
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
   - truncated outputs (shorter than half the input) rejected.
7. 🆕 **Self-test file.** Every project with a backend ships `tests/smoke.php`. The owner runs it from the browser; it is protected by the admin session when one exists. For every contract endpoint it calls:
   - one valid request, expecting `ok:true` and the documented keys;
   - one invalid request, expecting `ok:false` with a 4xx status.

   It prints a PASS/FAIL table and never modifies real data: it works on a temporary copy of `data/`.
8. 🆕 **Acceptance checklist.** The project documentation contains a manual checklist with one line per user-requested feature, in the form "do X → expect Y".
9. 🆕 **Edge cases.** Every endpoint handles:
   - an empty collection;
   - a missing id (404);
   - a duplicate submission;
   - a malformed JSON body (400).

---

## 5. Security

### 5.1 Already in place

1. **Secrets** (API keys, passwords) are stored server-side only and NEVER returned to the browser; `secret_status()` gives only "configured" and the last 4 characters.
2. **No credentials in seed data.** No passwords, hashes, API keys, tokens, secrets or OTP codes. Admin, user and account files start empty. **[P]**
3. **Admin and login.**
   - Use only the library helpers. Never custom `$_SESSION` keys or `session_start()`.
   - Protected actions call `admin_required()` first.
   - Passwords are hashed with `password_hash`, and the session id is regenerated at login. **[L]**
4. **Session cookie:** HttpOnly, SameSite=Lax, Secure on HTTPS, scoped to the project folder. **[L]**
5. **`data/` is closed to the web** with `.htaccess`. **[P]**

### 5.2 🆕 XSS — Cross-Site Scripting

6. **Text by default.** Any value that comes from the user, the server, the URL or `localStorage` is inserted with `textContent`, `setAttribute` or `createElement`, never with `innerHTML`, `outerHTML`, `insertAdjacentHTML` or `document.write`.
7. **Escaping when HTML is unavoidable.** If HTML must be built from data, escape every value with one shared `escapeHtml()` helper (`& < > " '`). Template literals that interpolate data into markup are forbidden without it.
8. **No dynamic code.**
   - No `eval`, no `new Function`, no `setTimeout` with a string.
   - No inline event handlers (`onclick="..."`) generated from data.
9. **Safe URLs.** URLs built from data are validated and accept only `http:`, `https:`, `mailto:` and relative paths; `javascript:` is rejected. External links opened in a new tab use `rel="noopener noreferrer"`.
10. **Server-side encoding.** Every string a PHP file outputs inside HTML (e-mails, any PHP-rendered page) goes through `htmlspecialchars($v, ENT_QUOTES, 'UTF-8')`.
11. **Chatbot and AI output.** A model's answer is rendered as text, or through a minimal markdown renderer that escapes HTML first. Model output is never injected as raw HTML.

### 5.3 🆕 CSRF — Cross-Site Request Forgery

12. **Origin check.** Every state-changing request (POST) is accepted only when the `Origin` header (or `Referer`, when `Origin` is missing) matches the app's own host. Otherwise it is rejected with 403. This check is implemented once in the library and called automatically for POST.
13. **JSON only for writes.** Protected writes accept only `Content-Type: application/json` and reject form-encoded bodies with 415. This prevents cross-site HTML form submissions.
14. **CSRF token for admin areas.**
    - When the app has an admin session, the `status` action returns a per-session `csrfToken`.
    - The frontend sends it in an `X-CSRF-Token` header on every POST.
    - Protected actions verify it with `hash_equals`.
15. **No writes over GET**, including "logout" and "delete" links.

### 5.4 🆕 Login and brute-force protection

16. **Attempt limit.** After 5 failed attempts within 15 minutes from the same IP, further attempts are refused for 15 minutes with 429. Attempts are stored in `data/login_attempts.json`, written through the locked helpers and pruned automatically.
17. **Constant delay.** A failed login answers after a fixed short delay (about 0.5 s) and with the same generic message: "Invalid password".
18. **Password policy.** Minimum 10 characters at `init`; also reject passwords equal to the app name or to "password".
19. **Session lifetime.**
    - The admin session expires after 8 hours of inactivity and after 24 hours in total.
    - Logout destroys the session and its cookie.
20. **Password change.** Changing the admin password requires the current password and regenerates the session id.
21. **No password recovery by default.** Unless the user asked for it, there is no "forgot password" flow. The documentation explains how the owner resets `data/admin.json` via FTP.

### 5.5 🆕 File uploads (only when the user asked for them)

22. **Whitelist.** Accept only an explicit list of extensions AND MIME types, verified with `finfo_file`, never trusting the client.
    - Images: jpg, png, webp, gif.
    - Documents: pdf.
    - Never accept svg, html, php, phtml, phar, js or any executable or scriptable type.
23. **Size limit.** Maximum 5 MB per file unless the user asked otherwise. Check both `$_FILES[...]['size']` and the upload error code.
24. **Renaming.** Store the file under a server-generated name (`new_id()` + validated extension); never use the client's file name in the path.
25. **Storage location.**
    - Uploads go to `uploads/`, which has an `.htaccess` that disables script execution (`php_flag engine off`, `RemoveHandler`/`RemoveType` for `.php` variants, plus `Require all denied` for anything that is not an allowed extension).
    - Private uploads go under `data/` and are served through a PHP endpoint that checks permissions.
26. **Images re-encoded.** Uploaded images are re-encoded with GD when available, which strips metadata and embedded payloads.
27. **Upload quota.** A maximum number of files per record and a total folder quota; refuse with 413 when exceeded.

### 5.6 🆕 E-mail (PHP `mail()`)

28. **Header injection.** Every value placed in a header (To, Subject, From, Reply-To) is rejected if it contains `\r` or `\n`. Addresses are validated with `FILTER_VALIDATE_EMAIL`.
29. **Fixed sender.** `From` is always a fixed address of the site, from a config constant. The visitor's address goes only in `Reply-To`, after validation.
30. **Fixed recipients.** Recipients of contact forms are fixed server-side; the request can never choose them.
31. **Safe body.**
    - Bodies are plain text (`Content-Type: text/plain; charset=UTF-8`).
    - When HTML is required, every inserted value is escaped with `htmlspecialchars`.
32. **Anti-spam.**
    - Every public form that sends e-mail has a hidden honeypot field and a minimum fill time (at least 3 s).
    - A per-IP rate limit allows at most 5 sends per hour, otherwise 429.
33. **Check the result.** `mail()`'s return value is checked: a false result answers `ok:false`, never a fake "Sent".

### 5.7 🆕 General hardening

34. **Security headers.** The library sends on every response: `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin`, `X-Frame-Options: SAMEORIGIN`.
35. **No secrets in client code.** No API keys or secrets in frontend code, `localStorage` or `sessionStorage`. The browser never calls a paid external API directly; all such calls go through a PHP endpoint.
36. **Protected outbound calls.** Server-side calls to paid APIs (e.g. OpenAI) have:
    - a timeout;
    - a maximum input length;
    - a per-IP rate limit.

    Unless the user asked for a public bot, they require the admin session or a configurable access mode.
37. **Path traversal.** Never build a file path from user input without a strict whitelist (`^[a-z0-9_-]+$`).
38. **Least information.** Error messages never reveal whether a user, file or record exists beyond what the feature needs.

---

## 6. Completeness

1. **The plan is a checklist, not inspiration.** Every key feature, page, component and special requirement that belongs in a file MUST be present.
2. **Never drop an item silently.** If an item cannot be delivered in full, implement its smallest working version.
3. **Requested features are guaranteed.**
   - Every feature the user explicitly requested must appear in the plan.
   - Every one that stores, sends or changes something must have its endpoint(s) in the API contract. **[P]**
4. **Finalization fills the gaps.** Code the plan requires but the file lacks is added. The output may be longer than the input.
5. **Coverage fixes.** When features are reported missing, add them and their endpoints; drop or merge only the generator's own proposals.
6. 🆕 **Every feature is reachable.** Each user-requested feature must be reachable from the UI: a button, link or section that leads to it. Dead code with no entry point does not count as delivered.
7. 🆕 **Delivery note.** The project documentation lists:
   - every user-requested feature, with its status (complete / smallest working version);
   - every manual step needed after install: admin password, API key, e-mail sender, file permissions.

---

## 7. Coherence

1. **One API contract binds everything.** Every endpoint and its fields are defined once:
   - one entry per operation;
   - action = one word;
   - params and body = plain field names.
2. **Same names everywhere.** Frontend and backend use exactly the contract's file names, action names, field names and response keys. Field names in seed data match the data models and the contract.
3. **Ids.** HTML ids are the single source of truth. JavaScript uses them as written and CSS styles what exists.
4. **Visual consistency.** The colour scheme and typography come from the plan and are applied exactly. Extra CSS reuses existing variables and breakpoints.
5. **Purpose kept.** Finalizing a file keeps its language and purpose unchanged.
6. **Output format.**
   - Code files: raw file content only, no markdown fences, no prose, no diff.
   - Structured outputs (plan, seed data, interview): ONE valid JSON object with exactly the requested shape and no extra keys.
7. 🆕 **One way to do each thing.**
   - One helper for API calls, one for HTML escaping and one for showing errors, reused everywhere in the JavaScript.
   - One validation and response style in every PHP file.
8. 🆕 **Consistent wording.** UI labels, error messages and the documentation use the same names for the same features and entities.

---
---

# Production Readiness Assessment

**What is assessed:** how far an app generated by WebForge under these rules is from an ideal production deployment, for a small business site or tool on shared PHP hosting.

**How to read the scores (1–10):**
- **Current** = MU-13.2 prompts plus the platform checks.
- **With proposal** = the 🆕 rules above added to the prompts, and the library-level ones (CSRF origin check, security headers, login throttling) implemented in `_lib.php`.

These scores are an engineering judgement based on the rules, the code of the platform checks and the generated projects tested so far. They are not measurements.

| # | Aspect | Current | With proposal | Main gap vs. ideal |
|---|---|:---:|:---:|---|
| 1 | Scoping & requirements fidelity | **8** | **8.5** | Very strong: fixed stack, feature cap, guaranteed user features checked by the platform. Ambiguous requests still depend on one plan written in a single pass. |
| 2 | Frontend correctness | **6** | **7.5** | Ids, classes, the default view and state classes are now verified. No runtime test in a real browser, no accessibility checks, no loading, empty or error states. |
| 3 | Backend correctness & robustness | **7** | **8** | Fixed contract, standard library, atomic writes with locks, syntax and wiring checks. Validation is mostly "string + length"; types and ranges are not enforced. |
| 4 | Verification & testing | **4** | **6** | Static checks are good, but nothing executes the app before delivery: no unit tests, no smoke tests, no end-to-end tests. The proposal adds a smoke test and an acceptance checklist; real automated browser testing is still missing. |
| 5 | Security — authentication & sessions | **6** | **8** | Hashing, session regeneration and HttpOnly/SameSite cookies are already in the library. Missing: brute-force throttling, session expiry, password policy. |
| 6 | Security — XSS | **3** | **7** | No rule today: generated JavaScript often uses `innerHTML` with data. This is the single biggest current risk, especially for chatbots that render AI output. |
| 7 | Security — CSRF | **4** | **8** | SameSite=Lax helps, but the library also accepts form-encoded POSTs. An Origin check plus a token makes this solid. |
| 8 | Security — uploads | **2** | **7** | No rules at all today; an upload feature would almost certainly be unsafe. The proposal covers the standard defences; the score is not higher because `.htaccess` hardening depends on the host. |
| 9 | Security — e-mail | **3** | **8** | No rules today against header injection or spam relay. The proposal closes the classic `mail()` abuses. |
| 10 | Secrets management | **7** | **8** | Secrets stay server-side, are never returned and are kept out of seeds, and `data/` is closed. They are stored in plain JSON, not encrypted. |
| 11 | Completeness | **7** | **8** | Checklist discipline plus the coverage check. Features can still be "present" but shallow; nothing verifies they work end to end. |
| 12 | Coherence & maintainability | **8** | **8.5** | One contract, one library and consistent conventions make the generated code readable. No coding-style rules for long files, no module structure beyond one `main.js`. |
| 13 | Data durability & scalability | **4** | **4** | JSON files with locks are fine for low traffic and single-server use. No backups, no migrations, no protection against concurrent heavy writes. Out of scope of these rules by design. |
| 14 | Observability & operations | **2** | **3** | No logging strategy, no error monitoring, no health check, no deploy or rollback procedure. Generated apps are blind in production. |
| 15 | Privacy & compliance (GDPR) | **2** | **4** | No cookie or privacy notice, no data-retention or deletion rules, no consent for contact forms. The proposal only declares what personal data is stored. |
| 16 | Accessibility | **4** | **4** | Semantic HTML, `alt` and `title` are required. No rules for labels, focus, contrast, keyboard navigation or ARIA. |
| 17 | Performance | **6** | **6** | Small vanilla stack and cache busting keep pages light. No image optimisation (only SVG placeholders), no minification, no caching rules for API reads. |

### Overall

| | Current | With proposal |
|---|:---:|:---:|
| **Weighted overall** (security ×2, testing ×1.5, others ×1) | **≈ 4.8 / 10** | **≈ 6.8 / 10** |
| **Verdict** | Good prototype / demo quality. Fine for showcasing and internal use; **not ready** for a public deployment that handles user input, logins or e-mail. | Acceptable for **low-risk public production**: small business sites, contact forms, admin-protected tools, low traffic. Still needs a human review for anything with payments, many users or sensitive personal data. |

### Top 5 actions by impact

1. **XSS rules and a shared `escapeHtml()`.** This closes the most likely real-world vulnerability.
2. **CSRF origin check + JSON-only writes + login throttling, inside `_lib.php`.** They are deterministic and model-independent: the library enforces them even when the generated code forgets.
3. **A smoke test per project, plus a platform step that runs it in the Preview sandbox before delivery.** This turns "static checks" into "the app actually works".
4. **Mail and upload rules, applied only when those features exist.** They are cheap and close the classic shared-hosting abuses.
5. **A minimal operations kit in every project:**
   - an error log file in `data/` (protected);
   - a backup and export of `data/`;
   - a privacy-notice placeholder when personal data is stored.

> Key principle: wherever possible, a security rule should live in the **library or a platform check**, not only in the prompt. Prompts make models *usually* comply; the library and the checks make the generated code comply *every time*.
