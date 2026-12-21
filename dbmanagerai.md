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

# 2 - AI Workspace Renderer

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

# 3 - PostgreSQL Sandbox & Connection Manager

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

# 4 - Real Databases: Connect, Import and Chat

Connect the application to real databases: PostgreSQL, MySQL, SQL Server, Oracle and SQLite.

The backend already exists in this app: the action `v1/db` and the retrieval in `v1/chat`. Read the description at the top of `packages/v1/db/db.py` first and do not rewrite it.
If `v1/db` is missing, read the skill `use-remote-db`, create the action `v1/db` with `add-redis`, `add-postgresql`, `add-milvus` and `add-s3`, and create `setup/db-storage`.

The remote database is only read. Imported tables are copied into the app, and the chat answers from the copy.

## API

Use relative URLs only. Send `Authorization: Bearer <token>` with every request except the sign-in:

- `POST /api/my/v1/db` with `{"action": "login", "engine": "mysql", "host", "port", "database", "username", "password", "tls": false}` returns `{"ok": true, "token", "engine", "tables": <number>}`. `engine` is `postgresql`, `mysql`, `sqlserver` or `oracle`. The default ports are 5432, 3306, 1433 and 1521. For Oracle, `database` is the service name
- `POST /api/my/v1/db` with `{"action": "login", "engine": "sqlite", "upload", "part", "parts", "file"}` signs in with a SQLite file. Send the file in parts of 700000 bytes, one after the other: `upload` is one random hexadecimal id of 32 characters, made with `crypto.getRandomValues` (`crypto.randomUUID` does not exist on http pages), the same for the whole file, `part` starts from 0, `file` is the base64 of `file.slice(start, start + 700000)`. Replies before the last are `{"ok": true, "received": <n>}`; the last one has the `token`
- `POST /api/my/v1/db` with `{"action": "tables"}` returns the remote tables: `{"ok": true, "tables": [{"schema", "name", "columns": [{"name", "type"}]}]}`
- `POST /api/my/v1/db` with `{"action": "import", "schema", "table", "limit": 1000}` copies a table. It returns `{"ok": true, "schema", "table", "rows": <number>, "truncated": <boolean>}`. Importing again replaces the copy. `limit` is at most 5000
- `GET /api/my/v1/db` returns the imported tables: `{"ok": true, "tables": [{"schema", "name", "columns", "rows": <number>, "truncated", "imported_at"}]}`
- `GET /api/my/v1/db?schema=<schema>&table=<name>&offset=0&limit=50` returns `{"ok": true, "rows": [{"<column>": <value>}]}`
- `POST /api/my/v1/db` with `{"action": "search", "query": "<text>", "limit": 5}` returns `{"ok": true, "results": [{"schema", "table", "kind", "row", "text", "score"}]}`. `kind` is `summary` or `row`
- `DELETE /api/my/v1/db` with `{"schema", "table"}` deletes one copy; with `{}` it deletes all of them. The remote database does not change
- `POST /api/my/v1/db` with `{"action": "logout"}` signs out

Every response can be wrapped in `body`. Read it as `const data = raw && "body" in raw ? raw.body : raw`. Treat every response as an error unless `data.ok` is true, and show `data.error`.
`schema` can be an empty string: send it back as you received it.

## Implement

- A connection form: engine, host, port, database, username, password and TLS. Changing the engine changes the default port. For SQLite show only a file picker
- Keep the token in `sessionStorage` under `truchat.dbToken`. Never store the password, and clear the field after the sign-in
- The list of remote tables with their columns and an "Import" button for each one
- The list of imported tables with the number of rows, and a clear label "First <n> rows only" when `truncated` is true
- A preview of the rows of an imported table, with previous and next page
- A search of the imported data
- "Delete" for one copy and "Delete all", with a confirmation, and "Sign out"
- When the error is `Not signed in or session expired`, remove the token and show the connection form

## Chat

The chat page gets a switch "Use my database", visible only when there is a token and off by default. When it is on, add one field to the existing chat request:

```json
{"db_token": "<token>"}
```

When it is off, do not send the field. The request must be exactly the same as before.
The chat finds the data itself and cites it as [number].

### Test checklist

Verify:

- Signing in with a wrong password shows the error
- Importing a table shows it in the imported tables with the right number of rows
- With the switch on, the chat answers "how many rows are there in <table>" and cites the table
- With the switch off, the chat knows nothing about the database
- After signing out, the chat switch disappears and the imported data is not reachable
- `npx tsc --noEmit -p tsconfig.app.json` and `npm run build` both pass

---

# 5 - Database Explorer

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

# 6 - SQL Workspace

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

# 7 - AI Insights Dashboard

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

# 8 - Final Polish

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
