# Database Manager

# 1 - Transform the AI Chat into a Visual PostgreSQL Workspace (Foundation)

Transform the existing AI-powered chat into a premium PostgreSQL workspace where AI is the engine behind the interface—not the interface itself.

Use:

* React
* TypeScript
* Tailwind CSS
* shadcn/ui
* Framer Motion
* Lucide React

Requirements:

* Fully responsive (mobile-first)
* Modern SaaS design
* No classic chatbot UI
* No chat bubbles
* Only one persistent AI prompt bar fixed at the bottom
* Everything above the prompt must be graphical

Build the application shell including:

* Responsive App Layout
* Left Sidebar
* Top Navigation
* Main Workspace
* Right Inspector Panel (desktop)
* Mobile Drawer
* Bottom AI Prompt Bar

Design inspiration:

* Supabase Studio
* Prisma Studio
* Vercel
* Linear
* Arc Browser
* Raycast
* Notion

Use:

* glassmorphism
* rounded corners
* elegant shadows
* subtle gradients
* premium spacing
* Framer Motion transitions
* reusable components

The interface should include placeholder cards and beautiful empty states.

### Test checklist

* Responsive on desktop/tablet/mobile
* Sidebar collapses correctly
* Mobile drawer works
* Bottom AI prompt stays fixed
* No traditional chat interface remains

---

# 2 - Sign in and accounts

Every user of the app has a truchat account. Each user sees only their own databases and imported tables, so nothing of the workspace may render before the user is signed in.

If the app already has this sign-in (a sign-in screen, `truchat_token` in `localStorage` and a helper that sends `Authorization: Bearer <token>`), for example because another template was run first, reuse it, check it against the rules below, and do not build a second one.

The backend action `v1/user` already exists in this app. Read the description at the top of `packages/v1/user/user.py` first and do not rewrite it.

## API

Use relative URLs only:

- `POST /api/my/v1/user` with `{"action": "register", "username", "password"}` creates the account and signs in. It returns `{"ok": true, "token": "<token>", "user": {"id": <number>, "username": "<name>"}, "expires_in": 28800}`. A name already taken returns HTTP 409
- `POST /api/my/v1/user` with `{"action": "login", "username", "password"}` returns the same. A wrong name or password returns HTTP 401 with `{"ok": false, "error": "Wrong username or password"}`; too many failed attempts return HTTP 429
- `GET /api/my/v1/user` with the token returns `{"ok": true, "user": {"id", "username"}}`, or HTTP 401 when the session expired
- `POST /api/my/v1/user` with `{"action": "logout"}` and the token signs out. It also disconnects the user's database on the server

Rules:

- Every response can be wrapped in `body`. Read it as `const data = raw && "body" in raw ? raw.body : raw`. When `data.ok` is false, show `data.error`.
- Username: 3 to 64 characters, lowercase letters, digits and `.` `_` `@` `-`. Password: at least 8 characters.
- Keep `{"token", "user"}` in `localStorage` under the key `truchat_token`. This truchat token is the only token in the browser. Never store a password.
- Create `src/lib/api.ts` with `api(path, { method, body })`: it sends JSON, adds `Authorization: Bearer <token>` when there is a token, unwraps `body`, and on HTTP 401 from any call except `login` and `register` removes `truchat_token`, dispatches `window.dispatchEvent(new Event("truchat:expired"))` and throws. Every call to `v1/user` and `v1/db` goes through `api`.
- Every chat request the prompt bar sends (`POST /api/my/v1/chat` or the streaming `/stream/web/v1/chat`) has the field `"token": "<token>"` in its JSON body, next to the fields it already sends.

## Implement

- `src/lib/auth.tsx`: `AuthProvider` and `useAuth()` with `user`, `token`, `loading`, `signIn(username, password)`, `register(username, password)`, `signOut()` and `notice`. On load, when `truchat_token` exists, check it with `GET /api/my/v1/user` and show a full-screen spinner meanwhile. On HTTP 401, or on the `truchat:expired` event, clear the user and the token and show the sign-in screen with `notice` = "Your session expired, sign in again". `signOut()` calls `logout`, then always clears `truchat_token`, `truchat_db` (step 5), the user, the token and all loaded data
- A sign-in screen: one centred card with a "Sign in" / "Create account" toggle, username and password fields with visible labels and `autoComplete`, a show/hide password button with an `aria-label`, a submit button that shows a spinner and disables the form while it runs, `notice` above the form and `data.error` under it with `role="alert"`. Enter submits
- Wrap the app in `AuthProvider`. Without a user show only the sign-in screen: the workspace, the prompt bar and every API call wait until the user is signed in
- A user menu in the Top Navigation with the username and "Sign out"; on mobile put it in the drawer

### Test checklist

* Creating an account and signing in both open the workspace
* A wrong password shows "Wrong username or password"
* Reloading the page keeps you signed in
* "Sign out" returns to the sign-in screen
* A wrong or expired token shows the sign-in screen with "Your session expired, sign in again"
* Every chat request has `"token"`

---

# 3 - AI Workspace Renderer

Replace conversational responses with graphical workspaces.

The AI must never create long conversations.

Instead, each command dynamically renders reusable React components.

Implement a renderer capable of switching workspace depending on AI intent.

Support example intents:

* Show Tables
* Database Overview
* Schema Explorer
* Show Indexes
* Slow Queries
* Query History
* Storage
* Performance
* Activity
* Empty State

Each workspace should animate with Framer Motion.

Include:

* Statistic Cards
* Dashboard Widgets
* Animated Cards
* Responsive Grids
* Skeleton Loading
* Empty States

Keep textual explanations minimal.

### Test checklist

Typing example commands should switch between graphical workspaces without creating chat messages.

---

# 4 - PostgreSQL Sandbox & Connection Manager

Create a built-in PostgreSQL Sandbox.

The sandbox should simulate a realistic production database of approximately 200 MB containing multiple schemas and thousands of records.

Example entities:

* Users
* Roles
* Permissions
* Orders
* Products
* Categories
* Inventory
* Payments
* Invoices
* Shipments
* Sessions
* Audit Logs
* Notifications
* Analytics

Sandbox actions:

* Reset
* Delete
* Recreate
* Duplicate
* Restore Demo Data

Deleting the sandbox must never affect external databases.

Create a graphical Connection Manager.

Each database appears as a card displaying:

* Name
* Host
* PostgreSQL Version
* Size
* Schemas
* Tables
* Active Connections
* Last Sync
* Status
* Environment Badge
* Favorite
* Tags

Support:

* Add Database
* Edit
* Duplicate
* Delete
* Test Connection
* SSL
* Connection String

### Test checklist

* Sandbox loads by default
* Sandbox actions update UI
* New fake connections can be added
* Connection cards are fully responsive

---

# 5 - Real Databases: Connect, Import and Chat

Connect the application to real databases: PostgreSQL, MySQL, SQL Server, Oracle and SQLite.

The backend already exists in this app: the action `v1/db` and the retrieval in `v1/chat`. Read the description at the top of `packages/v1/db/db.py` first and do not rewrite it.
If `v1/db` is missing, read the skill `use-remote-db`, create the action `v1/db` with `add-redis`, `add-postgresql`, `add-milvus` and `add-s3`, and create `setup/db-storage`.

The remote database is only read. Imported tables are copied into the app, and the chat answers from the copy.

## API

Use relative URLs only. Send the truchat user token from step 2 as `Authorization: Bearer <token>` with every request, also with the database `login`: use the `api` helper from step 2.
There is no database token: the truchat user token is the only token. `v1/db` keeps the connected database on the server for the signed-in user. Every user sees only their own imported tables.

- `POST /api/my/v1/db` with `{"action": "login", "engine": "mysql", "host", "port", "database", "username", "password", "tls": false}` connects the database and returns `{"ok": true, "engine", "tables": <number>}`. It does not return a token. `engine` is `postgresql`, `mysql`, `sqlserver` or `oracle`. The default ports are 5432, 3306, 1433 and 1521. For Oracle, `database` is the service name
- `POST /api/my/v1/db` with `{"action": "login", "engine": "sqlite", "upload", "part", "parts", "file"}` signs in with a SQLite file. Send the file in parts of 700000 bytes, one after the other: `upload` is one random hexadecimal id of 32 characters, made with `crypto.getRandomValues` (`crypto.randomUUID` does not exist on http pages), the same for the whole file, `part` starts from 0, `file` is the base64 of `file.slice(start, start + 700000)`. Replies before the last are `{"ok": true, "received": <n>}`; the last one is the result of the login
- `POST /api/my/v1/db` with `{"action": "tables"}` returns the remote tables: `{"ok": true, "tables": [{"schema", "name", "columns": [{"name", "type"}]}]}`
- `POST /api/my/v1/db` with `{"action": "import", "schema", "table", "limit": 1000}` copies a table. It returns `{"ok": true, "schema", "table", "rows": <number>, "truncated": <boolean>}`. Importing again replaces the copy. `limit` is at most 5000
- `GET /api/my/v1/db` returns the imported tables: `{"ok": true, "tables": [{"schema", "name", "columns", "rows": <number>, "truncated", "imported_at"}]}`
- `GET /api/my/v1/db?schema=<schema>&table=<name>&offset=0&limit=50` returns `{"ok": true, "rows": [{"<column>": <value>}]}`
- `POST /api/my/v1/db` with `{"action": "search", "query": "<text>", "limit": 5}` returns `{"ok": true, "results": [{"schema", "table", "kind", "row", "text", "score"}]}`. `kind` is `summary` or `row`
- `DELETE /api/my/v1/db` with `{"schema", "table"}` deletes one copy; with `{}` it deletes all of them. The remote database does not change
- `POST /api/my/v1/db` with `{"action": "logout"}` disconnects the database. The user stays signed in to truchat

Every response can be wrapped in `body`. Read it as `const data = raw && "body" in raw ? raw.body : raw`. Treat every response as an error unless `data.ok` is true, and show `data.error`.
`schema` can be an empty string: send it back as you received it.

## Implement

- A connection form: engine, host, port, database, username, password and TLS. Changing the engine changes the default port. For SQLite show only a file picker
- Do not store any token other than `truchat_token`. When the database `login` succeeds, set `truchat_db` to `"1"` in `localStorage`. Remove it after "Disconnect" and after signing out of truchat. Never store the password, and clear the field after connecting
- The list of remote tables with their columns and an "Import" button for each one
- The list of imported tables with the number of rows, and a clear label "First <n> rows only" when `truncated` is true
- A preview of the rows of an imported table, with previous and next page
- A search of the imported data
- "Delete" for one copy and "Delete all", with a confirmation, and "Disconnect", which calls `logout`. "Sign out" in the user menu (step 2) signs out of truchat
- HTTP 401 means the truchat session expired: the `api` helper already shows the sign-in screen
- When any other error says that no database is connected or that its session expired, remove `truchat_db` and show the connection form

## Chat

The chat page gets a switch "Use my database", visible only when `truchat_db` is set and off by default. When it is on, add one field to the existing chat request, next to the `token` field from step 2:

```json
{"token": "<token>", "db": true}
```

When it is off, do not send `db`. The request must be exactly the same as before, with `token`.
Never send `db_token`: it no longer exists.
The chat finds the data itself and cites it as [number].

### Test checklist

Verify:

- Signing in with a wrong password shows the error
- Importing a table shows it in the imported tables with the right number of rows
- With the switch on, the chat answers "how many rows are there in <table>" and cites the table
- With the switch off, the chat knows nothing about the database
- After "Disconnect", the chat switch disappears
- After signing out of truchat, the sign-in screen is shown and no `v1/db` data is reachable
- A second account does not see the first account's imported tables, and its chat does not find them
- `npx tsc --noEmit -p tsconfig.app.json` and `npm run build` both pass

---

# 6 - Database Explorer

Build a graphical PostgreSQL Explorer.

Include:

* Schema Tree
* Table Explorer
* Column Inspector
* Constraints
* Relationships
* Indexes
* Views
* Functions

Desktop:

* collapsible sidebar
* floating inspector

Mobile:

* bottom sheets
* drawers

Opening a table should display:

* Columns
* Constraints
* Indexes
* Relationships
* Sample Rows

No raw SQL except inside dedicated SQL Cards.

### Test checklist

Opening tables updates the explorer and inspector without page reloads.

---

# 7 - SQL Workspace

Create a premium SQL experience.

SQL must only appear inside SQL Cards.

Each SQL Card includes:

* Syntax Highlighting
* Copy
* Edit
* Explain
* Execute
* Save

Query results appear inside responsive tables supporting:

* Sorting
* Filtering
* Pagination
* Column Resize
* Row Selection
* CSV Export
* JSON Export

Use animated transitions.

### Test checklist

Executing demo SQL updates the result table and shows loading animations.

---

# 8 - AI Insights Dashboard

Generate AI-powered insight cards instead of chat messages.

Examples:

* Missing Index
* Unused Index
* Duplicate Records
* Slow Query
* Missing Foreign Key
* Missing Primary Key
* Storage Optimization
* Vacuum Recommendation
* Deadlock
* Security Issue
* Backup Reminder
* Replication Warning
* Growth Trend

Each card contains:

* Icon
* Severity
* Title
* Description
* Confidence
* Affected Objects
* Storage Impact
* Performance Impact
* Timestamp

Clicking a card opens a slide-over panel displaying:

* Explanation
* Affected Objects
* Generated SQL
* Execution Preview
* Estimated Improvement
* Before / After
* Related Docs
* Execute
* Save
* Dismiss

Insights refresh automatically after every executed query.

### Test checklist

Opening an insight displays the slide-over and action buttons; dismissing or executing updates the dashboard.

---

# 9 - Final Polish

Polish the application until it feels like a commercial PostgreSQL IDE.

Improve:

* animations
* spacing
* typography
* hover effects
* loading states
* transitions
* responsiveness
* accessibility
* dark mode
* reusable components
* performance

Remove all placeholder UI that is no longer needed.

The final result should resemble a blend of:

* Supabase Studio
* Prisma Studio
* Vercel Dashboard
* Linear
* Arc Browser

The AI should always render graphical workspaces instead of conversations.

### Final acceptance checklist

* No traditional chat interface
* AI prompt bar is the only persistent text input
* All responses are graphical
* Responsive across all screen sizes
* Sandbox operational
* Connection Manager operational
* Database Explorer operational
* SQL Workspace operational
* AI Insights operational
* Smooth Framer Motion animations throughout
* Premium SaaS-quality visual design
