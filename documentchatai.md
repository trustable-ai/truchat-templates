# Document Manager

# 1 - Document Management Workspace Foundation

IMPORTANT: Keep the application fully responsive and use Tailwind CSS.

Transform the existing chat application into a modern AI-powered Document Management Workspace.

Use:

- React
- TypeScript
- Tailwind CSS
- shadcn/ui
- Framer Motion
- Lucide React

Do not create a traditional chatbot.

Create the application structure:

## Main Layout

Desktop:

- Left sidebar
- Main workspace
- Right AI assistant panel

Mobile:

- Responsive drawer navigation
- Bottom sheets
- Collapsible panels

Create:

## Left Sidebar

Document Library containing:

- Search bar
- Recent Documents
- Categories
- Tags
- Upload button
- New Document button

## Main Workspace

Create an empty document area with:

- Empty state
- Selected document placeholder
- Document information header

## Right Panel

Create AI Assistant panel with:

- Context indicator
- Quick action buttons
- Prompt input

Use:

- rounded cards
- glassmorphism
- animations
- skeleton loading
- responsive design

### Test checklist

Verify:

- Layout works on desktop and mobile
- Sidebar opens/closes
- Panels resize correctly
- Empty states are displayed
- No classic chat bubbles exist

---

# 2 - Document Library and File Management

Implement the document management system.

Create a document model containing:

- id
- title
- type
- size
- author
- creation date
- modification date
- version
- category
- tags
- status

Support document types:

- PDF
- DOCX
- TXT
- Markdown

Build the Document Library interface.

Each document must appear as a card with:

- file icon
- title
- metadata
- tags
- status badge
- actions menu

Actions:

- Open
- Rename
- Duplicate
- Archive
- Delete

Add:

- Search
- Filtering
- Sorting
- Categories
- Collections

Use mock documents initially.

### Test checklist

Verify:

- Documents appear in the library
- Search filters documents
- Categories work
- Opening a document updates the workspace
- Actions modify document state

---

# 3 - Real Documents: S3, Tika and Milvus

Replace the mock documents with real documents stored by the backend.

The backend action `v1/docs` already exists in this app. Read `packages/v1/docs/docs.py` first.
It stores files in S3, extracts their text with Apache Tika and indexes the text in Milvus.
If `v1/docs` is missing, create it: read the skill `use-tika`, create the action `v1/docs`,
then add `add-s3`, `add-tika` and `add-milvus` to it, and create `setup/collection`.
`v1/docs` must also create the collection itself when it is missing.

Call it from the frontend with relative URLs only:

- `GET /api/my/v1/docs` returns `{"ok": true, "documents": [{"key", "title", "chunks"}]}`
- `GET /api/my/v1/docs?key=<key>` returns one document: `{"ok": true, "key", "title", "type", "size", "author", "pages", "modified", "chars", "text"}`
- `POST /api/my/v1/docs` with `{"name": "<file name>", "file": "<base64 content>"}` uploads and imports a file. It returns `{"ok": true, "key", "title", "chunks"}`
- `POST /api/my/v1/docs` with `{"key": "<key>"}` imports again a file already in S3
- `POST /api/my/v1/docs` with `{"query": "<text>", "limit": 5}` searches the text of all documents. It returns `{"ok": true, "results": [{"key", "title", "score", "text"}]}`
- `DELETE /api/my/v1/docs` with `{"key": "<key>"}` removes a document from the index. The file stays in S3. The document is no longer in the list or in the search results

Rules:

- Every response can be wrapped in `body`. Read it as `const data = raw && "body" in raw ? raw.body : raw`.
- When `data.ok` is false, show `data.error` to the user.
- The platform refuses requests over 1 MB. Send every file in parts of 700000 bytes, one after the other: cut it with `file.slice(start, start + 700000)`, read each part with `FileReader.readAsDataURL` and send only what is after the comma.
- For each part send `{"name", "upload", "part", "parts", "file"}`: `upload` is one random hexadecimal id of 32 characters, made with `crypto.getRandomValues` (`crypto.randomUUID` does not exist on http pages), the same for the whole file, `part` starts from 0, `parts` is the number of parts. Replies before the last are `{"ok": true, "received": <n>}`; the last reply is the result of the import. Use `received` for the progress bar.
- The document `key` is the document id everywhere in the UI.
- `title` is the document's own title, or the file name if it has none. It is the same in every response.
- The S3 key is `docs/<file name>`. Uploading the same file name again replaces the document.

Implement:

- Upload button and drag and drop: upload the file, show progress, then reload the library
- Library: load the list from `GET /api/my/v1/docs` instead of the mock documents
- Opening a document: load `GET /api/my/v1/docs?key=<key>` and show its text and metadata
- Delete action: call `DELETE` and remove the card
- Library search bar: call the search and show the matching documents with the matching text

Supported files: PDF, DOCX, XLSX, PPTX, TXT, Markdown, HTML and EML. Tika reads all of them.

### Test checklist

Verify:

- Uploading a PDF and a DOCX adds both to the library
- Opening a document shows its real text and title
- Searching a word that is inside a document finds that document
- Deleting a document removes it from the library
- No mock documents remain
- `npx tsc --noEmit -p tsconfig.app.json` and `npm run build` both pass

---

# 4 - Document Viewer and AI Notebook Workspace

Create the document workspace.

When a document is selected display:

## Document Header

Include:

- Editable title
- Version
- Status
- Author
- Export button
- Create new version button
- Delete button

## Content Area

Create a document viewer/editor supporting:

- Markdown rendering
- Editable text blocks
- Sections
- Headings
- Notes
- Comments
- Highlighted changes

Add AI Notebook mode.

The workspace should contain blocks:

- Document Content Block
- AI Summary Block
- Notes Block
- Extracted Information Block
- Suggested Questions Block

The AI should modify blocks instead of sending chat messages.

### Test checklist

Verify:

- Selecting a document opens its workspace
- Editing text updates the document
- AI blocks render correctly
- Sections expand/collapse

---

# 5 - AI Document Analysis Engine Interface

Transform the AI assistant into a contextual document analysis tool.

The AI panel must work only with the currently opened document.

Use the real text of the document: load it with `GET /api/my/v1/docs?key=<key>`.
Send each action to the model with `POST /api/my/v1/chat` and `{"input": "<instruction>\n\n<document text>"}`.
The answer is in the `output` field.
The model does not support a JSON mode: write in the instruction "Reply with only a JSON object, no prose, no code fences" and the exact JSON shape,
then parse `output` with `JSON.parse`. If parsing fails, retry once, then show the error.

Add quick actions:

- Summarize Document
- Extract Information
- Find Issues
- Generate Checklist
- Create Report
- Improve Text
- Compare Versions

Each action must generate visual results.

Examples:

## Summarize Document

Generate summary cards:

- Main topic
- Key points
- Important sections


## Extract Information

Generate information dashboard:

- People
- Dates
- Numbers
- Entities
- Tasks


## Find Issues

Generate review panel:

- Missing information
- Inconsistencies
- Suggestions


## Create Checklist

Generate interactive checklist cards.

Do not display long AI messages.

### Test checklist

Verify:

- Buttons generate different visual components
- AI always references the selected document
- Results appear inside workspace cards

---

# 6 - Document Intelligence and Workflow System

Add advanced document lifecycle features.

Implement:

## Version Management

Allow:

- Create version
- Compare versions
- Restore previous version

Create visual comparison:

- Added sections
- Removed sections
- Modified paragraphs


## Document Workflow

Add statuses:

- Draft
- Review
- Approved
- Published
- Archived

Create workflow timeline:

- Created
- Modified
- Sent for review
- Approved


## Semantic Search

Create intelligent search interface.

Use `POST /api/my/v1/docs` with `{"query": "<text>"}`. Show `score` as the relevance score
and the returned `text` as the matching passage.

Search documents by:

- keywords
- concepts
- related content

Display:

- matching documents
- similarity score
- related documents


## Document Connections

Create relationship visualization:

- linked documents
- references
- related topics

### Test checklist

Verify:

- Versions can be created
- Differences are displayed
- Status changes update UI
- Search finds related documents
- Connections appear visually

---

# 7 - Final Document Management SaaS Interface

Create the final professional SaaS experience.

Add:

# Dashboard Home

Create:

## Statistics Cards

Include:

- Total Documents
- Recent Documents
- Documents Under Review
- Documents Created This Week


## Recent Documents

Display:

- Preview
- Title
- Type
- Last Activity


## Quick Actions

Large buttons:

- New Document
- Upload File
- Import Cloud Document
- Create Template
- Search Documents


# Final Design System

Apply:

- Dark/light mode
- Premium spacing
- Smooth Framer Motion animations
- Drag and drop upload
- Responsive layouts
- Floating panels
- Beautiful empty states
- Loading skeletons
- Hover animations


Design inspiration:

- Notion
- Google Drive
- Obsidian
- ChatGPT Canvas
- Linear
- Vercel


Final requirements:

- No traditional chatbot interface
- AI works through document actions
- Every result is visual
- Documents are the center of the experience
- Fully responsive
- Production-quality SaaS interface


### Final acceptance checklist

- Upload flow works
- Document library works
- Document viewer works
- AI analysis works
- Version system works
- Search works
- Dashboard works
- Mobile experience works
- UI feels like a commercial product
