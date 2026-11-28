# Connecting a Vue.js Frontend to a PostgreSQL Database (Read-Only Reference)

## Overview: How Modern Web Apps Talk to Databases

In Intro to JavaScript, you learned how to fetch data from third-party APIs and dynamically update the Document Object Model (DOM). When building full-stack applications that read from your own database, the architecture adds two key layers:

1. **Why Browser JavaScript Cannot Connect Directly to PostgreSQL:** Code running in a web browser (including Vue.js) is publicly visible to anyone who opens Developer Tools. Putting database credentials inside frontend code would expose your database to the public internet. Furthermore, browsers communicate over HTTP/HTTPS, whereas PostgreSQL requires raw TCP connections.
2. **The Three-Tier Architecture:** To bridge this gap safely, applications use a backend API as a middleman:
* **Database Layer (PostgreSQL):** Stores structured data in tables and executes SQL queries.
* **Backend API Layer (Node.js + Express):** Runs on a server, holds database credentials securely, queries PostgreSQL, and exposes data as JSON over HTTP.
* **Frontend Layer (Vue 3):** Runs in the browser, calls the API with `fetch()`, and automatically updates the HTML whenever the underlying data changes.



---

## Step 1: Set Up the PostgreSQL Database

Before writing JavaScript, create a database and populate a sample table with read-only records. You can execute these SQL statements in `psql` or a database client like DBeaver:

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

---

## Step 2: Build the Read-Only Backend API (Node.js + Express)

Next, create a lightweight backend service that listens for HTTP `GET` requests, runs a `SELECT` query against PostgreSQL, and returns the rows as JSON.

### 1. Initialize the Project

Open a terminal, create a parent folder for the full-stack project, and initialize the `api` folder:

```bash
mkdir vue-postgres-demo
cd vue-postgres-demo
mkdir api && cd api
npm init -y
npm install express pg cors

```

* **`express`:** A minimal web framework for creating HTTP routes in Node.js.
* **`pg`:** The official PostgreSQL client library for Node.js.
* **`cors`:** Middleware enabling CORS so the Vue dev server (`localhost:5173`) can request data from the API (`localhost:3000`).

### 2. Enable ES Modules

Open `api/package.json` and add `"type": "module"` so you can use standard `import` statements:

```json
{
  "name": "api",
  "version": "1.0.0",
  "type": "module",
  "dependencies": {
    "cors": "^2.8.5",
    "express": "^4.21.2",
    "pg": "^8.13.1"
  }
}

```

### 3. Write the Server Code

Create a file named `api/server.js` and add the following code (replace `your_postgres_password` with your local database password):

```javascript
import express from 'express';
import cors from 'cors';
import pg from 'pg';

const app = express();
const PORT = 3000;

// Allow requests from the Vue frontend dev server
app.use(cors());

// Configure the PostgreSQL connection pool
const pool = new pg.Pool({
  user: 'postgres',
  host: 'localhost',
  database: 'js_demo',
  password: 'your_postgres_password',
  port: 5432,
});

// Define a read-only GET endpoint
app.get('/api/courses', async (req, res) => {
  try {
    const result = await pool.query('SELECT * FROM courses ORDER BY id ASC');
    res.json(result.rows);
  } catch (err) {
    console.error('Database query error:', err);
    res.status(500).json({ error: 'Failed to retrieve courses' });
  }
});

app.listen(PORT, () => {
  console.log(`API running at http://localhost:${PORT}`);
});

```

### 4. Start and Verify the API

Run the server from the `api` directory:

```bash
node server.js

```

Open `http://localhost:3000/api/courses` in your browser. You should see the three database rows formatted as a JSON array. Leave this terminal running.

---

## Step 3: Scaffold the Vue 3 Frontend

In vanilla JavaScript, rendering database rows requires manually selecting a `<tbody>` element, looping through JSON objects, calling `document.createElement('tr')`, and appending nodes. Frontend frameworks like **Vue.js** eliminate that manual DOM manipulation through **declarative rendering** and **reactivity**.

Open a **second terminal window**, navigate back to the `vue-postgres-demo` root folder, and create a new Vue 3 application using Vite:

```bash
cd vue-postgres-demo
npm create vite@latest frontend -- --template vue
cd frontend
npm install
npm run dev

```

Vite will start a local development server (usually at `http://localhost:5173`).

---

## Step 4: Fetch and Display the Data in Vue

Open `frontend/src/App.vue` and replace its contents with the code below. A Single-File Component (`.vue`) groups a component's JavaScript logic (`<script setup>`), HTML markup (`<template>`), and CSS styles (`<style scoped>`) in one place.

```vue
<script setup>
import { ref, onMounted } from 'vue';

// Reactive state variables: updating .value automatically updates the HTML
const courses = ref([]);
const loading = ref(true);
const error = ref(null);

async function fetchCourses() {
  try {
    const response = await fetch('http://localhost:3000/api/courses');
    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }
    courses.value = await response.json();
  } catch (err) {
    error.value = err.message;
  } finally {
    loading.value = false;
  }
}

// Lifecycle hook: runs automatically once the component is added to the page
onMounted(() => {
  fetchCourses();
});
</script>

<template>
  <main class="container">
    <h1>Course Catalog (Live from PostgreSQL)</h1>

    <!-- Conditional rendering based on reactive state -->
    <p v-if="loading">Loading courses from database...</p>
    <p v-else-if="error" class="error">Error: {{ error }}</p>

    <!-- Loop over the courses array and render one <tr> per record -->
    <table v-else>
      <thead>
        <tr>
          <th>ID</th>
          <th>Course Code</th>
          <th>Title</th>
          <th>Credits</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="course in courses" :key="course.id">
          <td>{{ course.id }}</td>
          <td><strong>{{ course.code }}</strong></td>
          <td>{{ course.title }}</td>
          <td>{{ course.credits }}</td>
        </tr>
      </tbody>
    </table>
  </main>
</template>

<style scoped>
.container {
  max-width: 700px;
  margin: 2rem auto;
  font-family: system-ui, -apple-system, sans-serif;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 1rem;
}

th, td {
  border: 1px solid #ccc;
  padding: 0.75rem;
  text-align: left;
}

th {
  background-color: #f4f4f4;
}

.error {
  color: #b00020;
  font-weight: bold;
}
</style>

```

---

## How Vue Connects to What You Already Know

| Vanilla JavaScript Concept | Vue 3 Equivalent in This Demo | What It Does |
| --- | --- | --- |
| `let courses = [];` + manual DOM updates | `const courses = ref([]);` | Wraps data in a reactive reference so changing `courses.value` automatically re-renders the UI. |
| `fetch(url).then(...)` / `async` & `await` | `fetch('http://localhost:3000/api/courses')` | Uses the exact same browser `fetch()` API you already know to retrieve JSON. |
| `DOMContentLoaded` event listener | `onMounted(() => { ... })` | Runs initialization code right after Vue renders the component into the DOM. |
| `if / else` toggling `.hidden` classes | `v-if` / `v-else-if` / `v-else` | Conditionally adds or removes HTML elements based on `loading` and `error` states. |
| `for...of` loop + `createElement('tr')` | `v-for="course in courses" :key="course.id"` | Repeats the `<tr>` template block once for every object in the `courses` array. |
| `element.textContent = course.title` | `{{ course.title }}` | Interpolates JavaScript expressions directly into HTML text safely. |

---

## Where to Go Next

If you want to explore full-stack JavaScript development beyond this course, look into these topics next:

* **Environment Variables (`.env`):** Moving database passwords out of `server.js` into a `.env` file using Node's built-in `--env-file` flag or the `dotenv` package so secrets are never committed to Git.
* **Client-Side Filtering & Computed Properties:** Using Vue's `computed()` function to add a live search bar that filters the `courses` table in memory as you type.
* **Full CRUD Operations:** Adding Express `POST`, `PUT`, and `DELETE` routes paired with Vue forms (`v-model`) to create, edit, and delete database records.
