# Vue + PostgreSQL Demo

A minimal full-stack demo used in class to show how a **Node.js/Express API** and a **Vue 3 frontend** work together with a **PostgreSQL** database.

It illustrates the three-tier architecture:

1. **Database (PostgreSQL)** — stores the `courses` table and answers SQL queries.
2. **Backend (Node.js + Express)** — keeps database credentials off the client, queries PostgreSQL, and returns JSON over HTTP.
3. **Frontend (Vue 3 + Vite)** — runs in the browser, calls the API with `fetch()`, and renders the rows declaratively.

Browser JavaScript can never talk to PostgreSQL directly (credentials would be public, and browsers speak HTTP while Postgres speaks TCP), so the API acts as the middleman.

## Project Structure

```
Vue Demo/
├── frontend/                  # Vue 3 + Vite dev app
│   ├── index.html
│   ├── vite.config.js
│   └── src/
│       ├── main.js            # Mounts the Vue app to #app
│       └── App.vue            # Fetches /api/courses and renders the table
├── vue-postgres-demo/         # Node.js backend
│   ├── server.js              # Express app + pg connection pool + GET /api/courses
│   ├── package.json           # express, pg, cors
│   └── api/                   # Leftover scaffolding from the tutorial (no server code)
├── Student_tutorial.md        # Step-by-step lesson (read this first)
└── Student_tutorial.html      # Same lesson, browser-friendly copy
```

## Prerequisites

- **Node.js** 18+ (developed on Node 24) and npm
- **PostgreSQL** 14+ running locally (developed on PostgreSQL 16)

## Setup

### 1. Create the database

Run the following in `psql` or a client such as DBeaver:

```sql
CREATE DATABASE js_demo;
\c js_demo

CREATE TABLE courses (
    id SERIAL PRIMARY KEY,
    code VARCHAR(20) NOT NULL,
    title VARCHAR(100) NOT NULL,
    credits INT NOT NULL
);

INSERT INTO courses (code, title, credits) VALUES
('CIS 101', 'Intro to JavaScript', 3),
('CIS 250', 'Intro to Software Engineering', 4),
('CIS 280', 'Applied Artificial Intelligence', 3);
```

### 2. Start the API

```bash
cd vue-postgres-demo
npm install
```

Open `server.js` and update the `pg.Pool` settings (`user`, `password`, `database`) to match your local PostgreSQL installation, then start it:

```bash
node server.js
# API running at http://localhost:3000
```

Verify it in the browser at <http://localhost:3000/api/courses> — you should see a JSON array of the three course rows. Leave this terminal running.

### 3. Start the frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open <http://localhost:5173>. The page shows the **Course Catalog (Live from PostgreSQL)** table loaded from the API.

## How It Works

**Request flow:** Browser → `GET http://localhost:3000/api/courses` → Express → `SELECT * FROM courses` → PostgreSQL → rows back as JSON → Vue re-renders the table.

| Endpoint | Method | Description |
| --- | --- | --- |
| `/api/courses` | GET | Returns all rows from `courses`, ordered by `id` |

**Backend highlights** (`vue-postgres-demo/server.js`):

- `cors()` middleware so the Vite dev server (port 5173) is allowed to call the API (port 3000).
- `pg.Pool` holds the database connection settings.
- Errors are caught and returned as `500 { "error": "Failed to retrieve courses" }`.

**Frontend highlights** (`frontend/src/App.vue`):

| Vanilla JS concept | Vue 3 equivalent used here |
| --- | --- |
| `let courses = []` + manual DOM updates | `const courses = ref([])` (reactive state) |
| `DOMContentLoaded` listener | `onMounted(() => fetchCourses())` |
| `if/else` toggling `.hidden` | `v-if` / `v-else-if` / `v-else` for loading & error states |
| `for` loop + `createElement('tr')` | `v-for="course in courses" :key="course.id"` |
| `element.textContent = ...` | `{{ course.title }}` interpolation |

## Troubleshooting

- **`ECONNREFUSED 5432`** — PostgreSQL isn't running, or the host/port in `server.js` is wrong.
- **`password authentication failed`** — update the `password` field in `vue-postgres-demo/server.js`.
- **`relation "courses" does not exist`** — you connected to the wrong database (the SQL in step 1 creates a `js_demo` database and `courses` table).
- **Browser reports CORS errors** — make sure the API is running on port 3000 before loading the frontend.
- **`MODULE_TYPELESS_PACKAGE_JSON` warning** — harmless; add `"type": "module"` to `vue-postgres-demo/package.json` to silence it.

## Going Beyond

Ideas for extending the demo are listed at the end of `Student_tutorial.md`: move secrets into a `.env` file, add client-side filtering with `computed()`, and build full CRUD routes with Vue forms (`v-model`).
