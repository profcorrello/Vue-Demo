<script setup>
import { ref, onMounted } from 'vue';

// Reactive state variables (replaces the old data() return object)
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

// Lifecycle hook: runs automatically when the component mounts to the DOM
onMounted(() => {
  fetchCourses();
});
</script>

<template>
  <main class="container">
    <h2>Course Catalog (Live from PostgreSQL)</h2>

    <p v-if="loading">Loading courses from database...</p>
    <p v-else-if="error" class="error">Error: {{ error }}</p>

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