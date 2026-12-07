# ALMS — Viva Preparation Guide
### CSE470 Software Engineering — Group 09

This document explains, from the ground up, what technology this project uses, why it was chosen, how the code achieves the MVC architecture, and what every one of the 35 features does and where to find it in the code. Every code reference below states the exact **folder and file** it lives in, so if you're asked "what does this do, and where is it," you can answer both parts.

---

# PART 1 — Understanding the Technology

## 1.1 What is Node.js, in plain terms?

Node.js is **not a programming language** — it's a program that lets you run JavaScript *outside* a web browser, on a server. Normally, JavaScript only runs inside a browser (to make web pages interactive). Node.js takes the same JavaScript language and gives it the ability to do things a browser can't: read/write files, listen for network requests, talk to a database, and so on.

So when you run:
```
node server.js
```
you're telling Node.js: "run this JavaScript file as a standalone program." That program (`server.js`) starts listening for web requests on a port (e.g. `http://localhost:3000`), which is exactly what a web server does.

**Why this matters for the project**: instead of learning two different languages (say, JavaScript for the browser and PHP for the server), everything in this project — server-side logic, database queries, and even the templates that generate HTML — is written in one language: JavaScript.

## 1.2 What is Express.js?

Node.js by itself is very low-level — it can technically handle web requests, but you'd have to manually parse URLs, handle different HTTP methods (GET/POST), manage routing, etc. **Express.js** is a *framework* built on top of Node.js that handles all of that plumbing for you, so you just write:

```js
app.get('/tasks/hub', ctrl.getTaskHub);
```
and Express takes care of matching that URL, extracting parameters, and calling your function when a browser requests that page.

This project uses Express for **every single page and form submission** — it's the backbone of the whole app.

## 1.3 What is EJS?

**EJS (Embedded JavaScript)** is a *templating engine*. It lets you write what looks like normal HTML, but with small pieces of JavaScript embedded in it (inside `<% %>` tags) to insert dynamic data — a user's name, a list of tasks, an `if` statement to show/hide something. Every file in the `views/` folder is an `.ejs` file. The server fills in the dynamic parts and sends the *finished* HTML to the browser — the browser itself never runs EJS, it just receives plain HTML.

## 1.4 What is MySQL / mysql2?

MySQL is the actual database — the software that stores all the data (users, tasks, habits, etc.) in tables, the same MySQL that runs inside XAMPP. `mysql2` is the **library** this project uses from within Node.js to talk to that MySQL database — send it queries, get results back. Specifically it uses `mysql2/promise`, the version that lets you `await` a query instead of dealing with callbacks.

## 1.5 Why this stack was chosen (Node.js/Express/EJS/MySQL) over "the normal method"

By "the normal method," think of the classic beginner approach: a static HTML/CSS/JavaScript front-end, a separate PHP backend (or none at all), and a MySQL database managed through phpMyAdmin in XAMPP — where the PHP file directly contains a mix of HTML, PHP logic, and raw SQL queries all in the same file.

Here's the concrete difference:

| | "Normal method" (plain PHP/XAMPP style) | This project (Node.js/Express/EJS/MySQL) |
|---|---|---|
| Where does HTML come from? | Often hardcoded inside PHP files, mixed with logic | Kept separate in `views/*.ejs`, only receives data it needs |
| Where does the SQL live? | Frequently written directly inside the same file that outputs HTML | Isolated entirely inside `models/*.js` — no other file ever writes raw SQL |
| How do you handle a URL like `/tasks/edit/5`? | Usually manual — checking `$_GET` variables yourself, or one giant PHP file per page | A dedicated `routes/*.js` file declares the URL pattern, Express parses `5` out automatically as `req.params.id` |
| Can two people work on the same feature without touching the same file? | Difficult — one big file often does everything | Yes — one person can edit `views/tasks-list.ejs` while another edits `models/Task.js` without conflicting |
| Structure enforced by a framework? | No — nothing stops you from writing spaghetti code | Yes — Express *requires* you to register routes, which naturally pushes you toward separating concerns |

The key phrase here is **"we followed a framework"**. A framework doesn't just provide convenience functions — it imposes *structure*. Express doesn't let you just dump code anywhere; you register a route, which calls a controller function, which is a completely separate file from your HTML template and separate again from your database code. This structural requirement is what makes clean MVC realistically achievable — with the "normal method," nothing enforces that separation, so it degrades into one big mixed file as the project grows. With a framework, the separation is baked into how you're *forced* to write the code in the first place.

---

# PART 2 — What is MVC, and How This Project Achieves It

## 2.1 What MVC means

**MVC = Model, View, Controller.** It's a way of splitting an application into three responsibilities so that each piece only does one job:

- **Model** — owns the data. Talks to the database. Nothing else.
- **View** — owns what the user sees. Turns data into HTML. Nothing else.
- **Controller** — owns the *flow*. Receives a request, asks the Model for data, decides what to do, hands data to the View to render, sends the response. Nothing else.

## 2.2 Why "the normal method" struggles to achieve this cleanly

In a single PHP file that both queries the database *and* prints HTML *and* handles form submission logic, all three roles are tangled together in one place. Nothing stops the SQL query, the HTML, and the "what happens when this form is submitted" logic from being written in the same 200-line file. You *can* discipline yourself to separate concerns manually, but nothing about the language or setup requires it — so in practice it rarely happens cleanly, especially with 5 different people contributing.

## 2.3 This project's folder structure, mapped to MVC

```
config/       → connects to the database (supporting role, not one of the 3)
models/       → M — one file per data entity (Task.js, Habit.js, Note.js, ...), every one
                    only ever does db.query(...) and returns rows. No HTML, no request handling.
views/        → V — one .ejs file per screen. Only receives data and turns it into HTML.
                    No direct database calls happen from any file in here.
controllers/  → C — one file per feature area. Reads the request, calls a Model
                    function, decides success/failure, tells a View to render.
routes/       → maps a URL + HTTP method to a specific Controller function.
middleware/   → code that runs on *every* matching request before it reaches a
                    controller — used here for authentication gates and shared checks.
server.js     → the entry point that wires all of the above together and starts
                    listening for requests.
```

Because Express *requires* you to explicitly wire `route → controller function`, and because every controller in this project consistently `require()`s a model instead of writing SQL itself, the separation isn't just a convention the team agreed to — it's structurally very hard to violate by accident.

## 2.4 The Request Lifecycle (how one click travels through the code)

Every single feature in this app follows the exact same path. Here it is, step by step, using "click Edit on a task" as the example:

1. **Browser** sends `GET /tasks/edit/5`.
2. **`server.js`** has already mounted every route file (`app.use('/', taskRoutes)`, etc.) — Express checks each one in order to find a match.
3. **`routes/taskRoutes.js`** has the line `router.get('/tasks/edit/:id', ctrl.getEditTask)` — this matches, and Express extracts `5` as `req.params.id`.
4. Before reaching the controller, **`middleware/moduleAccessMiddleware.js`**'s `requireModule('tasks', [...])` function runs first (it's applied via `router.use(...)` at the top of `taskRoutes.js`) — it checks whether the Tasks module is enabled for this user; if not, it redirects away before the controller ever runs.
5. **`controllers/taskController.js`**'s `getEditTask` function runs. It calls `Task.findById(5, userId)`.
6. **`models/Task.js`**'s `findById` runs the actual SQL (`SELECT * FROM tasks WHERE id = ? AND user_id = ?`) against the database and returns the row.
7. Back in the controller, that data is handed to `res.render('tasks-create', { task, ... })`.
8. **`views/tasks-create.ejs`** receives that `task` object and fills in the HTML form fields with its values (title, priority, etc.).
9. Express sends the finished HTML back to the **browser**.

Every one of the 35 features below follows this same nine-step shape — only the specific route, controller, model, and view file names change.

---

# PART 3 — Core Infrastructure (not one specific feature, but what makes everything else run)

These files aren't tied to a single one of the 35 features — they're the shared foundation every feature depends on.

## 3.1 `package.json` — project root

Lists what external code this project depends on (installed into `node_modules/` via `npm install`):

- **`express`** — the web framework (see 1.2)
- **`ejs`** — the templating engine (see 1.3)
- **`mysql2`** — talks to the MySQL database (see 1.4)
- **`express-session`** — keeps a logged-in user "remembered" across page loads using a cookie (explained in 3.6)
- **`bcryptjs`** — scrambles ("hashes") passwords before storing them, so even if the database were somehow read directly, no one can see the actual password
- **`dotenv`** — loads settings like database credentials from a `.env` file instead of hardcoding them in the source code

`"scripts": { "start": "node server.js" }` is why `npm start` works as an alternative to `node server.js`.

## 3.2 `server.js` — the entry point, explained section by section

*(Full file lives at the project root: `server.js`)*

```js
require('dotenv').config();
```
Loads variables from a `.env` file (like database password) into `process.env`, so they're never hardcoded into the source.

```js
const express = require('express');
const session = require('express-session');
const path    = require('path');
const db      = require('./config/db');
```
Pulls in the Express framework, the session library, Node's built-in `path` tool (for building file paths that work on any OS), and the database connection object (defined in `config/db.js`, see 3.3).

```js
const authRoutes      = require('./routes/authRoutes');
... (13 more route imports)
```
Every feature's route file is imported here so it can be "mounted" (registered) further down.

```js
const app  = express();
const PORT = process.env.PORT || 3000;
```
Creates the actual Express application object. `PORT` defaults to 3000 if nothing else is specified in the environment.

```js
app.set('view engine', 'ejs');
app.set('views', path.join(__dirname, 'views'));
```
Tells Express "when a controller calls `res.render('some-file', ...)`, look for `some-file.ejs` inside the `views/` folder, and process it with the EJS engine."

```js
app.use(express.urlencoded({ extended: true }));
app.use(express.json());
app.use(express.static(path.join(__dirname, 'public')));
```
Three middleware registrations that run on *every* request:
- `urlencoded` — reads normal HTML `<form>` submissions and makes the fields available as `req.body`.
- `json` — same idea, but for requests sending JSON instead of a form.
- `static` — anything inside the `public/` folder (like `public/css/style.css`) is served directly to the browser as-is, no controller involved.

```js
app.use(session({
  secret: process.env.SESSION_SECRET || 'alms-secret-key-470',
  resave: false,
  saveUninitialized: false,
  cookie: { maxAge: 1000 * 60 * 60 * 24 }
}));
```
Sets up session support (see 3.6 for the full explanation of how login state is remembered). `cookie.maxAge` is in milliseconds — `1000 * 60 * 60 * 24` = 24 hours, so a login stays valid for a day.

```js
app.use((req, res, next) => {
  res.locals.user    = req.session.user    || null;
  res.locals.success = req.session.success || null;
  res.locals.error   = req.session.error   || null;
  delete req.session.success;
  delete req.session.error;
  next();
});
```
This is the **Flash Messages Middleware**. `res.locals` is a special object whose properties are automatically available inside *any* `.ejs` view rendered during this request — without this, every single controller would have to manually pass `user`, `success`, and `error` to every `res.render(...)` call. This one middleware makes them globally available instead. It also immediately `delete`s the success/error messages from the session right after reading them — that's what makes a flash message ("Task created!") disappear after being shown exactly once, instead of reappearing on the next page.

```js
app.use((req, res, next) => {
  const user = req.session.user;
  const isSetupRelatedPath = req.path.startsWith('/setup') || req.path.startsWith('/logout') || req.path.startsWith('/api');
  if (user && user.setup_completed != 1 && !isSetupRelatedPath) {
    return res.redirect('/setup');
  }
  next();
});
```
**Feature 1's enforcement** — the Setup Gate. If a logged-in user hasn't finished the setup wizard yet, this forces every page they try to visit back to `/setup`, so nobody can type a feature's URL directly and skip picking a role/modules first.

```js
app.use(async (req, res, next) => {
  res.locals.enabledSlugs = [];
  if (req.session.user && req.session.user.setup_completed == 1) {
    const enabled = await Module.findEnabledForUser(req.session.user.id);
    res.locals.enabledSlugs = enabled.map(m => m.slug);
  }
  next();
});
```
**Part of Feature 4** — makes the list of this user's currently-enabled module slugs (e.g. `['tasks','health','journal']`) available to every view, so `header.ejs` can decide which sidebar links to show.

```js
app.use(notificationMiddleware);
```
**Feature 13** — runs the due-reminders/due-alarms check on every request. Fully explained in section 3.4.

```js
app.use('/', authRoutes);
app.use('/', dashboardRoutes);
... (12 more)
```
Registers every feature's routes. All mounted at `/` because each route file already spells out its own full path (e.g. `/tasks/hub`) — there's no shared prefix being added here.

```js
app.get('/api/notifications', async (req, res) => { ... });
```
A small JSON endpoint the browser calls every 60 seconds via JavaScript (`fetch`) to check for new due reminders/alarms without needing a full page reload.

```js
app.get('/', (req, res) => { ... });
```
The root URL `/` — sends a logged-out visitor to `/login`, a logged-in-but-not-set-up user to `/setup`, and everyone else to `/dashboard`.

```js
async function initDB() { ... }
initDB().catch(err => console.error('[DB] Startup init failed ->', err.message));
```
Explained fully in 3.3 below — creates every table if it doesn't already exist, and seeds starter data (roles, modules, categories).

```js
if (require.main === module) {
  app.listen(PORT, () => { console.log(`[ALMS] Server running -> http://localhost:${PORT}`); });
}
module.exports = app;
```
`app.listen(PORT)` is the line that actually starts the server listening for real network connections — everything before this just *configured* the app. The `if` check means this only happens when you run `node server.js` directly (local development); if this file is instead *imported* by another program (as happens on Vercel's serverless hosting), it skips starting its own server and just exports the configured `app` object for the hosting platform to use.

## 3.3 `config/db.js` — the database connection

```js
const mysql = require('mysql2/promise');

const pool = mysql.createPool({
  host:     process.env.DB_HOST || '127.0.0.1',
  user:     process.env.DB_USER || 'root',
  password: process.env.DB_PASSWORD || '',
  database: process.env.DB_NAME || 'alms_db',
  port:     parseInt(process.env.DB_PORT || '3306', 10),
  waitForConnections: true,
  connectionLimit: 10
});

module.exports = pool;
```
A **connection pool** (not a single connection) — instead of opening a new connection to MySQL for every query (slow), it keeps up to 10 connections open and ready, handing one out whenever a query needs to run. Every one of the `DB_*` values falls back to XAMPP's defaults (`root` user, no password, port `3306`) if no `.env` file overrides them — which is why this project runs immediately after installing XAMPP with zero configuration.

Every single model file in `models/` starts with `const db = require('../config/db');` — this one pool object is shared across the *entire application*, which is why only one file ever needs to know the actual database credentials.

### `initDB()` and the table-creation pattern

Every table in `server.js`'s `initDB()` function is created with:
```sql
CREATE TABLE IF NOT EXISTS tasks ( ... )
```
`IF NOT EXISTS` means this is **safe to run every single time the app starts** — the first time, it creates the table; every time after that, it does nothing (the table's already there). This is why you never have to manually set up the database yourself — starting the server for the first time creates and seeds all 28 tables automatically.

Look for `INSERT IGNORE` in the roles/modules/categories sections — `IGNORE` means "if a row with this exact ID already exists, silently skip it instead of throwing a duplicate-key error." This is what makes the starter data (the 3 roles, 14 modules, 6 categories) safe to re-insert every restart too.

## 3.4 `middleware/notificationMiddleware.js` — Feature 13, Due Notifications

This function runs on **every single request** a logged-in user makes (registered via `app.use(notificationMiddleware)` in `server.js`). Each time, it:
1. Calls `Reminder.findDue(userId, 5)` — finds up to 5 reminders whose `due_at` has already passed and haven't been shown yet (`notified_at IS NULL`).
2. Loops through the user's enabled alarms, checking each one's `frequency` (daily/weekdays/custom) against today's day-of-week, and its `time_of_day` against the current time, skipping any already triggered today.
3. Builds a combined list (`res.locals.dueNotifications`) of whichever reminders/alarms are due right now, and marks them as shown so they don't repeat.
4. This same `res.locals.dueNotifications` value is what both the header's bell icon *and* the `/api/notifications` endpoint use — they don't run this logic twice.

## 3.5 `middleware/moduleAccessMiddleware.js` — Features 4 & 5

Explained in full in section 2.4 and again under Feature Group 1 below — exports one function, `requireModule(slug, prefixes)`, that every feature's route file calls to gate its own URLs behind "is this module currently enabled for this user."

## 3.6 Session & Authentication — `controllers/authController.js` + `routes/authRoutes.js`

**How does the server "remember" you're logged in between page loads?** HTTP itself has no memory — every request is independent. `express-session` solves this: when you log in successfully, the server stores your info (`req.session.user = {...}`) in server-side memory, and sends your browser a cookie containing just a random session ID. On every future request, your browser automatically sends that cookie back, and `express-session` uses it to look up your stored data again as `req.session.user`.

**`postLogin`** (`controllers/authController.js`):
```js
const match = await bcrypt.compare(password, user.password);
```
The password typed into the form is never compared directly against the stored password — `bcrypt.compare` re-hashes the typed password using the same scrambling algorithm and checks if the *hashes* match. This is why `postRegister` calls `bcrypt.hash(password, 10)` before ever saving a new user — the real password is never stored anywhere, only its irreversible hash.

**`logout`**: `req.session.destroy()` wipes the session data entirely, so the next request has no `req.session.user` and is treated as logged out.

---

# PART 4 — Full Worked Example: Task Manager (the pattern every other feature follows)

Reading through this section once means you can explain *any* of the other 34 features, since they're all built the exact same way.

**`routes/taskRoutes.js`**
```js
router.use(requireModule('tasks', ['/tasks']));

router.get('/tasks/hub',       ctrl.getTaskHub);
router.get('/tasks/new',       ctrl.getCreateTask);
router.get('/tasks/edit/:id',  ctrl.getEditTask);
router.post('/tasks/create',   ctrl.postCreateTask);
router.post('/tasks/edit/:id', ctrl.postEditTask);
router.get('/tasks/view',      ctrl.getTaskList);
router.post('/tasks/done/:id', ctrl.markDone);
router.post('/tasks/delete/:id', ctrl.deleteTask);
```
`router.use(requireModule(...))` runs before every route below it in this file — if the Tasks module is disabled for this user, none of these routes will execute their controller function. Each following line reads as "when this HTTP method + URL pattern is requested, call this controller function." `:id` means "whatever value is here, make it available as `req.params.id`."

**`controllers/taskController.js`** — `postCreateTask`:
```js
exports.postCreateTask = async (req, res) => {
  if (!req.session.user) return res.redirect('/login');
  const { title, description, category, priority, difficulty, availability } = req.body;
  if (!title || !title.trim()) { req.session.error = 'Task title is required.'; return res.redirect('/tasks/new'); }
  try {
    const category_id = await Category.findOrCreate(category);
    await Task.create(req.session.user.id, {
      category_id, title: title.trim(), description, priority, difficulty, availability
    });
    req.session.success = 'Task created successfully!';
    res.redirect('/tasks/view');
  } catch (err) {
    console.error('Create error:', err);
    req.session.error = 'Failed to create task.';
    res.redirect('/tasks/new');
  }
};
```
Line by line:
- `if (!req.session.user)` — every write action re-checks login status even though setup-gate middleware also checks this, as a safety net.
- `const { title, ... } = req.body` — destructures the submitted form fields (available because of `express.urlencoded` in `server.js`).
- The `if (!title...)` line is **server-side validation** — even if the browser's own `required` attribute were bypassed, the server refuses to save a titleless task.
- `Category.findOrCreate(category)` — turns whatever category name was typed (existing or brand new) into a `category_id`, creating the category row if it's new.
- `Task.create(...)` — the only line that actually touches the database, and it's inside the Model, not here.
- `req.session.success = '...'` — sets a flash message the *next* page load will show (via the Flash Messages Middleware in `server.js`) — then immediately deleted after being shown once.
- `res.redirect('/tasks/view')` — sends the browser to the task list instead of rendering HTML directly here; this list re-fetches from the database, so it always shows the true current state.
- The `try/catch` means if anything in the `try` block throws (e.g. a database connection failure), the user gets a friendly error message and a redirect, instead of the whole server crashing or a raw error message leaking to them.

**`models/Task.js`** — `create`:
```js
create: async (userId, data) => {
  const [result] = await db.query(
    `INSERT INTO tasks (user_id, category_id, title, description, priority, difficulty, availability, status)
     VALUES (?, ?, ?, ?, ?, ?, ?, 'pending')`,
    [userId, data.category_id || null, data.title, data.description || '',
     data.priority || 'medium', data.difficulty || 'normal', data.availability || 'flexible']
  );
  return result;
}
```
The `?` placeholders are **parameterized queries** — the actual values are passed as a separate array, never concatenated directly into the SQL string. This is the standard defense against SQL injection: even if a user typed `'; DROP TABLE tasks; --` as a task title, it would be inserted as a harmless literal string, never executed as SQL.

**`views/tasks-create.ejs`** (the form) — the key line:
```html
<input id="taskTitle" type="text" name="title" placeholder="What needs to be done?" required autofocus value="<%= titleValue %>">
```
`<%= titleValue %>` is EJS's "output this value, HTML-escaped" tag — on the *create* page `titleValue` is empty, but on the *edit* page the exact same template is reused with `titleValue` set to the existing task's title, so the same file serves both "new" and "edit" without duplicating the form.

**Why one form file serves two purposes**: `getCreateTask` renders `tasks-create.ejs` with `task: null`, while `getEditTask` renders the *same* view with `task: <the real row>`. Throughout the template, expressions like `<%= currentTask ? currentTask.title : '' %>` decide what to show based on whether `task` was passed in — this avoids maintaining two nearly-identical form files.

---

# PART 5 — Feature Group 1 (Foundational Features)

> A note on numbering: the codebase's own comments explicitly confirm Features 1, 4, and 5 by number (shown below). The remaining items in this original range are named in the project's README but not individually numbered in a surviving spec document — they're presented here in their documented order rather than with invented exact numbers, since claiming false precision would be worse than being upfront about it.

### 1. User Role Selection & Workspace Recommendation *(confirmed Feature 1)*
**What it does**: on first login, asks the user to pick a role (Student / Professional / Freelancer) before anything else, and won't let them skip it.
**Files**: `controllers/setupController.js` (`getSetup`, `postRole`) · `models/Role.js` · `views/setup.ejs` · enforced by the Setup Gate middleware in `server.js` (section 3.2).
**Key logic**: `postRole` saves `role_id` via `User.updateRole`, then immediately updates `req.session.user.role` too, so the rest of the session reflects the choice without needing a fresh database read.

### 2. Module Selection During Setup
**What it does**: after picking a role, the user chooses which of the 14 available modules (Tasks, Health, Finance, etc.) they actually want turned on.
**Files**: `controllers/setupController.js` (`postModules`) · `models/Module.js` (`enableForUser`) · `views/setup.ejs`.
**Key logic**:
```js
await Module.deleteUserModules(userId);
for (const modId of selected) { await Module.enableForUser(userId, modId); }
await User.completeSetup(userId);
```
Clears any previous selection, then re-inserts exactly the modules just chosen — simple and always leaves the `user_modules` table in a correct state, however many times setup is re-run.

### 3. Module Customization (Enable/Disable Later)
**What it does**: after setup, a user can turn any module on or off anytime from Settings.
**Files**: `controllers/moduleController.js` (`toggleModule`) · `views/settings.ejs` · route in `routes/dashboardRoutes.js`.
**Key logic**: `Module.toggleUserModule` just flips the `is_enabled` column between 0 and 1 — it never touches the `modules` table itself or any of the user's actual task/note/habit rows.

### 4. Module Access Enforcement *(confirmed Feature 4)*
**What it does**: a disabled module's pages become genuinely inaccessible (not just hidden from the menu) and its sidebar link disappears.
**Files**: `middleware/moduleAccessMiddleware.js` (blocks the route) · the "Enabled Modules Lookup" middleware in `server.js` (hides the nav link) · `views/header.ejs` (`<% if(enabledSlugs.indexOf('tasks') !== -1){ %>`).
**Key logic** (full explanation in section 2.4): `requireModule(slug, prefixes)` only checks paths belonging to its own module, so one disabled module can never accidentally block a different, still-enabled one.

### 5. Data Preservation on Disable *(confirmed Feature 5)*
**What it does**: turning a module off never deletes anything — turn it back on and every task/note/habit is exactly as it was.
**Files**: same as Feature 4 — this isn't separate code, it's what `toggleUserModule` *doesn't* do (it never runs a `DELETE` on the feature's own tables, only `UPDATE user_modules SET is_enabled = ...`).
**Why this matters for a viva answer**: if asked "how do you guarantee no data loss," the honest answer is architectural — the toggle and the data live in *completely separate tables* (`user_modules` vs. `tasks`/`habits`/etc.), so there's no code path that could delete one while touching the other.

### 6. Task Manager — Create, Edit, Track
**What it does**: full task CRUD with title, description, and status (pending/done).
**Files**: `routes/taskRoutes.js` · `controllers/taskController.js` · `models/Task.js` · `views/tasks-create.ejs`, `views/tasks-list.ejs` — fully walked through in Part 4 above.

### 7. Task Organization — Priority, Difficulty, Category & Filters
**What it does**: every task also carries a priority (low/medium/high), difficulty, and a category — plus, on the list page, dropdown filters to narrow tasks down by status, priority, or category.
**Files**: `controllers/taskController.js` (`getTaskList`) · `models/Task.js` (`findAllByUser` with the `filters` parameter) · `models/Category.js` (`findOrCreate`) · `views/tasks-list.ejs`.
**Key logic**:
```js
findAllByUser: async (userId, filters = {}) => {
  const conditions = ['t.user_id = ?'];
  const params = [userId];
  if (filters.status) { conditions.push('t.status = ?'); params.push(filters.status); }
  if (filters.priority) { conditions.push('t.priority = ?'); params.push(filters.priority); }
  if (filters.category_id) { conditions.push('t.category_id = ?'); params.push(filters.category_id); }
  ...
}
```
The `filters` parameter defaults to an empty object, so any existing code calling this function *without* filters behaves exactly as before — each active filter just adds one more `AND` condition to the query. `Category.findOrCreate` (used on the create/edit form) lets someone pick an existing category from a dropdown-with-suggestions *or* type a brand new one — it looks up the name case-insensitively first, and only creates a new row if nothing matched.

---

# PART 6 — Feature Group 2 (Features 8–14)

### 8. Notes — Create, Edit, Search, Pin, Delete
**Files**: `controllers/notesController.js` · `models/Note.js` · `views/notes-list.ejs`, `views/notes-form.ejs` · `routes/notesRoutes.js`.
**Key logic** — search:
```js
findAllByUser: async (userId, searchQuery) => {
  let sql = 'SELECT * FROM notes WHERE user_id = ?';
  if (searchQuery) { sql += ' AND (title LIKE ? OR content LIKE ?)'; params.push(`%${searchQuery}%`, `%${searchQuery}%`); }
  sql += ' ORDER BY is_pinned DESC, updated_at DESC';
}
```
`LIKE '%word%'` matches the search term anywhere inside the title or content. `ORDER BY is_pinned DESC` means pinned notes always float to the top regardless of when they were last edited.
**Pin**: `UPDATE notes SET is_pinned = 1 - is_pinned` — a neat one-line toggle: if it's currently `1`, `1-1=0`; if `0`, `1-0=1`.

### 9. Calendar — Event Management
**Files**: `controllers/calendarController.js` · `models/CalendarEvent.js` · `views/calendar-list.ejs`, `views/calendar-form.ejs`.
Standard CRUD for events with a title, start time, and end time.

### 10. Calendar Conflict Detection
**What it does**: refuses to save a new/edited event if it overlaps an existing one, and tells you exactly which event it clashes with.
**Files**: `models/CalendarEvent.js` (`findConflict`) · `controllers/calendarController.js` (`validateEvent`, checked before every create/edit).
**Key logic**:
```sql
SELECT id, title, start_time, end_time FROM calendar_events
WHERE user_id = ? AND start_time < ? AND end_time > ?
```
This is the classic **interval overlap test**: two time ranges A and B overlap if `A.start < B.end AND A.end > B.start`. Here, the *new* event's end/start are passed in as the two `?` placeholders, checked against every *existing* event's start/end. If any row comes back, they conflict.

### 11. Reminders (+ Complete/Snooze)
**Files**: `controllers/reminderController.js` · `models/Reminder.js` · `views/reminders-form.ejs`, `views/reminders-list.ejs`.
Each reminder has one `due_at` datetime. Feature 13 (below) is what actually surfaces a reminder once its time passes.
**Complete**: reuses the existing `Reminder.delete` — a "completed" one-time reminder has served its purpose, so removing it *is* completing it.
**Snooze**:
```js
snooze: async (id, userId, minutes) => {
  await db.query('UPDATE reminders SET due_at = DATE_ADD(NOW(), INTERVAL ? MINUTE), notified_at = NULL WHERE id = ? AND user_id = ?', [minutes, id, userId]);
}
```
Pushes the due time forward and clears `notified_at` back to null, so the due-check in the notification middleware naturally picks it up again once the new time arrives — no separate "is it snoozed" flag needed.

### 12. Alarms with Recurring Schedules (+ Dismiss/Snooze)
**Files**: `controllers/alarmController.js` · `models/Alarm.js` · `views/alarms-form.ejs`, `views/alarms-list.ejs`.
Unlike a reminder (one fixed date+time), an alarm repeats: `frequency` is `daily`, `weekdays`, or `custom` (with specific `days_of_week` like `MO,WE,FR`), plus a `time_of_day`. `last_triggered_at` stops it firing more than once on the same calendar day.
**Dismiss**: `UPDATE alarms SET last_triggered_at = NOW(), snooze_until = NULL` — acknowledges it for today.
**Snooze**: sets `snooze_until` to now + N minutes; the notification check treats "snoozed and the time has passed" as its own separate due-condition, independent of the normal daily schedule check — so it can re-fire even though it already triggered once today.

### 13. Due Notifications *(confirmed Feature 13; combines Reminders + Alarms)*
**What it does**: a bell icon in the top bar shows a live count of anything currently due; clicking it opens a panel listing each one with its action buttons; a background check every 60 seconds picks up anything newly due without a page refresh.
**Files**: `middleware/notificationMiddleware.js` (explained fully in 3.4) · the `/api/notifications` route in `server.js` · the panel markup and JavaScript in `views/header.ejs`.
**Notable design point**: the polling endpoint doesn't run its own separate due-check — it reuses `res.locals.dueNotifications`, the exact same value the middleware already computed earlier in the same request. Two independent copies of the same check used to race each other and could each "steal" the same notification before the other saw it; reusing one shared result fixed that.

### 14. Subject Management *(confirmed Feature 14)*
**Files**: `controllers/subjectController.js` · `models/Subject.js` · `views/subjects-list.ejs`, `views/subjects-form.ejs`.
Simple CRUD (name, code, instructor) — but subjects are the anchor that Assignments, Examinations, and Study Sessions all optionally link back to via `subject_id`.

---

# PART 7 — Feature Group 3 (Features 15–21)

### 15. Assignment Management
**Files**: `controllers/assignmentController.js` · `models/Assignment.js` · `views/assignments-form.ejs`, `views/assignments-list.ejs`.
Standard CRUD, plus `getStats` (counts total/completed/overdue — used by both the Study hub and the Reports engine). Due date/time is entered as two separate fields (date + time) and combined server-side via `utils/dateTime.js`'s `combineDateTime()` — explained in Part 3's timezone note below.

**A subtle but important detail — `utils/dateTime.js`:**
```js
function combineDateTime(dateStr, timeStr) {
  if (!dateStr || !timeStr) return null;
  return `${dateStr} ${timeStr.length === 5 ? timeStr + ':00' : timeStr}`;
}
```
This builds a MySQL-ready `"YYYY-MM-DD HH:MM:SS"` string using plain text concatenation — it never passes the value through a JavaScript `Date` object first. That's deliberate: `new Date(...).toISOString()` converts to UTC internally, which can silently shift a date or time by several hours depending on the server's timezone. Avoiding `Date`/`toISOString()` entirely for anything the user typed keeps what's saved *exactly* what was entered.

### 16. Examination Management with Countdown
**Files**: `controllers/examController.js` · `models/Examination.js` (`findUpcomingByUser`) · `views/exams-form.ejs`, `views/exams-list.ejs`.
`findUpcomingByUser(userId, limit)` filters to `exam_date >= NOW()` — the "countdown" itself (days/hours remaining) is calculated in the view by comparing that date to the current time when the page renders.

### 17. Study Session Management
**Files**: `controllers/studySessionController.js` · `models/StudySession.js` · `views/study-sessions-form.ejs`, `views/study-sessions-list.ejs`.
Sessions have a `status` (planned/completed/missed); `getStats` sums `duration_minutes` only for completed sessions, which feeds directly into the Productivity Report (Feature 32).

### 18. Sleep Tracking
**Files**: `controllers/sleepController.js` · `models/SleepLog.js` · `views/sleep-form.ejs`, `views/sleep-list.ejs`.
Logs bedtime, wake time, computed duration, and a quality rating. `getAverageMinutes(userId, days)` averages `duration_minutes` over the last N days — used by the Life Score (Feature 33).

### 19. Water Intake Tracking
**Files**: `controllers/waterController.js` · `models/WaterLog.js` · `views/water-form.ejs`, `views/water-list.ejs`.
`getTodayTotal` sums every log entered today — this is what powers the daily progress bar shown on the Water page and Health hub.

### 20. Exercise Tracking
**Files**: `controllers/exerciseController.js` · `models/ExerciseLog.js` · `views/exercise-form.ejs`, `views/exercise-list.ejs`.
`getWeeklyMinutes` sums the last 7 days of `duration_minutes` — compared against a 150-minute weekly guideline in the Life Score and Recommendations.

### 21. Mood Tracking
**Files**: `controllers/moodController.js` · `models/MoodLog.js` · `views/mood-form.ejs`, `views/mood-list.ejs`.
Mood is picked from a fixed emoji set (great/good/okay/low/bad) rather than free text, which is what makes it possible to score numerically later (see the `MOOD_SCORES` table in the Reports engine, Feature 33).

---

# PART 8 — Feature Group 4 (Features 22–28)

### 22. Medication Reminder
**Files**: `controllers/medicationController.js` · `models/Medication.js` · `views/medications-form.ejs`, `views/medications-list.ejs`.
Same recurring-schedule shape as Alarms (`frequency` + `days_of_week` + `time_of_day`), plus a `toggleEnabled` action so a medication can be paused without deleting its history.

### 23. Habit Management
**Files**: `controllers/habitController.js` · `models/Habit.js` · `views/habits-form.ejs`, `views/habits-list.ejs`.
A habit itself is just a name/description/frequency. Checking in is handled separately (`toggleToday`, below), which is what makes streak calculation possible.

### 24. Habit Streak Calculation
**Files**: `models/Habit.js` (`computeStreaks`, `toggleToday`, `getStreaks`).
**Key logic** — checking in:
```js
toggleToday: async (habitId, userId) => {
  const already = await Habit.isCheckedInToday(habitId, userId);
  if (already) { /* DELETE today's log — un-checking */ }
  else { /* INSERT today's log */ }
  return !already;
}
```
One button acts as a toggle: tapping it again un-checks today if you already had.

**Key logic** — the streak algorithm:
```js
function computeStreaks(logDates) {
  const days = [...new Set(logDates.map(d => toDateOnly(d).getTime()))].sort((a,b) => b-a).map(t => new Date(t));
  let longest = 1, run = 1;
  for (let i = 1; i < days.length; i++) {
    if (diffInDays(days[i-1], days[i]) === 1) run++;
    else { longest = Math.max(longest, run); run = 1; }
  }
  longest = Math.max(longest, run);
  // current streak: only counts if the most recent check-in was today or yesterday
  const gapFromToday = diffInDays(toDateOnly(new Date()), days[0]);
  let current = 0;
  if (gapFromToday <= 1) {
    current = 1;
    for (let i = 1; i < days.length; i++) {
      if (diffInDays(days[i-1], days[i]) === 1) current++;
      else break;
    }
  }
  return { current, longest };
}
```
Explained plainly: take every date this habit was checked in, remove duplicates, sort newest-first. **Longest streak** scans the whole list counting how many *consecutive* calendar days appear in a row anywhere in the history, keeping the biggest run seen. **Current streak** only counts from *today backwards* — and only if the most recent check-in was today or yesterday (if it's been 2+ days since the last check-in, the current streak is correctly zero, even though a longest streak still exists from before).

### 25. Screen Time Recording
**Files**: `controllers/screenTimeController.js` · `models/ScreenTimeLog.js` · `views/screen-time-form.ejs`, `views/screen-time-list.ejs`.
Each entry is tagged `productive` or `non_productive` — this tagging is what Feature 27 aggregates.

### 26. Social Media Usage Tracking
**Files**: `controllers/socialMediaController.js` · `models/SocialMediaLog.js` · `views/social-media-form.ejs`, `views/social-media-list.ejs`.
Per-platform time logging; `getWeeklyByPlatform` groups the last 7 days by platform for the Digital Wellbeing hub's breakdown.

### 27. Productive Time Analysis
**Files**: `models/ScreenTimeLog.js` (`getSummary`) — combines both Screen Time *and* Social Media data.
**Key logic**:
```js
const productive = screen_time's productive minutes;
const nonProductive = screen_time's non-productive minutes + ALL social media minutes (always counted as non-productive);
const productivePct = Math.round((productive / total) * 100);
```
Social media time is *always* folded into the non-productive side, regardless of platform — the assumption being no social media browsing counts as "productive" screen time in this model.

### 28. Expense Tracking
**Files**: `controllers/expenseController.js` · `models/Expense.js` · `views/expenses-form.ejs`, `views/expenses-list.ejs`.
Each row is typed `expense` or `income`. `getSummary` sums both sides and returns `balance = totalIncome - totalExpense` — a negative balance is what triggers the "spending more than earning" recommendation (Feature 34).

---

# PART 9 — Feature Group 5 (Features 29–35)

### 29. Savings Goal Management
**Files**: `controllers/savingsGoalController.js` · `models/SavingsGoal.js` (a `class`, not a plain object — the only model in the app written this way, functionally equivalent) · `views/savings-goals-form.ejs`, `views/savings-goals-list.ejs`.
**Key design point**: a goal's "amount saved so far" is **never stored as a number on the goal itself** — it's always computed live by summing every row in `savings_contributions` for that goal:
```js
const [totals] = await db.query(`SELECT goal_id, COALESCE(SUM(amount), 0) AS saved FROM savings_contributions WHERE user_id = ? GROUP BY goal_id`, [userId]);
```
This mirrors how a real bank balance works — it's the sum of a transaction log, not a number you edit directly — which also means the contribution history (each individual deposit) is never lost.

### 30. Goal Management
**Files**: `controllers/goalController.js` · `models/Goal.js` · `views/goals-form.ejs`, `views/goals-list.ejs`.
**Key design point**: a goal's status (not started / in progress / completed / overdue) is likewise **derived, not stored**:
```js
function deriveStatus(progressPercent, targetDate) {
  if (progressPercent >= 100) return 'completed';
  if (targetDate && new Date(targetDate) < new Date(new Date().toDateString())) return 'overdue';
  if (progressPercent > 0) return 'in_progress';
  return 'not_started';
}
```
This runs every time goals are fetched, so the status is always correct for *today*, even for a goal nobody has opened in weeks — there's no stored status value that could go stale.

### 31. Journal Management
**Files**: `controllers/journalController.js` · `models/JournalEntry.js` · `views/journal-form.ejs`, `views/journal-list.ejs`.
Create/edit/search (same `LIKE` search pattern as Notes, Feature 8), plus an optional mood tag per entry, and `getDaysWrittenLast30` — a simple writing-consistency count distinct from the full streak engine Habits uses.

### 32. Productivity Report Generation
**Files**: `models/ReportEngine.js` (`getProductivityReport`).
Pulls task completion rate, assignment completion rate, study session completion rate, habit check-in consistency, and the productive-screen-time percentage — all fetched fresh in parallel with `Promise.all([...])`, then turned into a small list of plain-English `insights` sentences.

### 33. Life Balance Report (Life Score)
**Files**: `models/ReportEngine.js` (`getLifeScore`).
Computes one **0–100 score per enabled module** (Tasks, Study, Health, Habits, Digital Wellbeing, Finance), then averages those into one overall number. Crucially, it only scores modules the user has actually *enabled* — `enabledSlugSet(userId)` is checked before each component, so a user without Finance enabled isn't penalized for having no expense data.

### 34. Personalized Recommendation Generation
**Files**: `models/ReportEngine.js` (`getRecommendations`).
This is a **rule-based system**, not AI — a fixed list of `if` conditions, each checking one real number against a threshold (e.g. "average sleep this week under 7 hours," "weekly exercise under 150 minutes," "3 mood check-ins in a row have been low"). Any rule that matches pushes one recommendation object onto a list; the function returns at most 6.

### 35. Recommendation Explanation
**Files**: same as Feature 34 — every recommendation object already carries its own `reason` string built from the real numbers that triggered it:
```js
recommendations.push({
  icon: 'fa-running',
  message: 'Fit in a bit more physical activity this week.',
  reason: `You've logged ${weeklyExercise} minutes of exercise in the last 7 days, under the ${EXERCISE_WEEKLY_TARGET_MIN}-minute weekly guideline.`
});
```
This is why every suggestion on the Reports page comes with a specific, data-backed sentence explaining *why* — the explanation isn't a separate feature bolted on afterward, it's generated in the same breath as the recommendation itself, from the same data.

---

# PART 10 — Other Things Worth Knowing

## Database schema at a glance

28 tables total, created by `initDB()` in `server.js`. Nearly every feature table follows the same shape: an `id`, a `user_id` foreign key (`ON DELETE CASCADE` — deleting a user automatically cleans up all their data), the feature-specific columns, and `created_at`/`updated_at` timestamps. The exceptions worth remembering:
- **`user_modules`** — the join table connecting `users` and `modules`, with its own `is_enabled` flag (Features 2–5).
- **`habit_logs`** — has a `UNIQUE KEY (habit_id, log_date)`, which is what makes it impossible to accidentally log the same habit twice on the same day.
- **`savings_contributions`** — a running log, never summarized into `savings_goals` itself (Feature 29).

## Common viva questions and how to answer them

- **"Why Node.js and not PHP?"** — see Part 1.5. The short answer: one language end-to-end, and a framework (Express) that structurally enforces MVC instead of just hoping developers keep code organized.
- **"Show me how MVC works using an example."** — walk through Part 4 (Task creation) out loud, naming each file as you go.
- **"What happens if I disable a module — is my data safe?"** — Features 4 & 5: the toggle only touches `user_modules`, never the feature's own table.
- **"How does the streak count work?"** — Feature 24: walk through `computeStreaks` conceptually (consecutive calendar days, current vs. longest).
- **"Are your recommendations AI-generated?"** — No — explicitly rule-based (Feature 34), a fixed set of threshold checks against real data, chosen deliberately so every suggestion can explain itself (Feature 35).
- **"How do you prevent SQL injection?"** — every single query uses `?` parameterized placeholders (see Part 4's `Task.create` example) — no query in the entire codebase builds SQL by concatenating user input directly into a string.
- **"How are passwords protected?"** — `bcrypt.hash()` on register, `bcrypt.compare()` on login (Part 3.6) — the real password is never stored.

## Running the project (recap)

```
node server.js
```
(not `server node.js` — that's read as two separate words by the terminal). Requires MySQL running (via XAMPP) first. The first run creates and seeds every table automatically.

## If something goes wrong during the live demo

- Server won't start / crashes immediately with a `SyntaxError` mentioning a file → check that file for stray leftover `<<<<<<<` merge markers (this exact issue happened once and is now fixed — but if it's ever seen again, that's what it means).
- "Failed to load X" flash message → almost always means MySQL isn't running, or the module for that feature isn't enabled for the currently logged-in test account.
- A page loads but a feature's nav link is missing → that module is disabled for this account; check/enable it under Settings.
