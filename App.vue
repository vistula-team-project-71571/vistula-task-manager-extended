<script setup>
import { ref, computed, onMounted } from "vue";

const config = ref(null);
const tasks = ref([]);
const categories = ref([]);
const loading = ref(false);
const errorMessage = ref("");
const successMessage = ref("");

const title = ref("");
const description = ref("");
const categoryId = ref("");
const editingId = ref(null);

const categoryFilter = ref("all");
const statusFilter = ref("all");
const newCategoryName = ref("");

const baseUrl = "./";

async function request(path, options = {}) {
  const response = await fetch(`${config.value.supabaseUrl}/rest/v1/${path}`, {
    ...options,
    headers: {
      apikey: config.value.supabasePublishableKey,
      Authorization: `Bearer ${config.value.supabasePublishableKey}`,
      "Content-Type": "application/json",


async function request(path, options = {}) {
  const response = await fetch(
    `${config.value.supabaseUrl}/rest/v1/${path}`,
    {
      ...options,
      headers: {
        apikey: config.value.supabasePublishableKey,
        Authorization: `Bearer ${config.value.supabasePublishableKey}`,
        "Content-Type": "application/json",
        ...options.headers,
      },
    }
  );

  if (!response.ok) {
    const details = await response.text();
    throw new Error(details || `Request failed: ${response.status}`);
  }

  const responseText = await response.text();

  // Supabase may return an empty body for successful writes.
  if (!responseText) return null;

  return JSON.parse(responseText);
}

}

async function loadCategories() {
  categories.value = await request("categories?select=*&order=name.asc");
}

async function loadTasks() {
  loading.value = true;
  errorMessage.value = "";

  try {
    let path = "tasks?select=*,categories(name)&order=id.desc";

    if (categoryFilter.value !== "all") {
      path += `&category_id=eq.${encodeURIComponent(categoryFilter.value)}`;
    }

    if (statusFilter.value !== "all") {
      path += `&completed=eq.${statusFilter.value === "completed"}`;
    }

    tasks.value = await request(path);
  } catch (error) {
    errorMessage.value = `Could not load tasks: ${error.message}`;
  } finally {
    loading.value = false;
  }
}

async function refreshData() {
  await loadCategories();
  await loadTasks();
}

async function saveTask() {
  errorMessage.value = "";
  successMessage.value = "";

  if (!title.value.trim() || !categoryId.value) {
    errorMessage.value = "Enter a title and select a category.";
    return;
  }

  const payload = {
    title: title.value.trim(),
    description: description.value.trim() || null,
    category_id: Number(categoryId.value),
  };

  try {
    if (editingId.value !== null) {
      await request(`tasks?id=eq.${editingId.value}`, {
        method: "PATCH",
        headers: { Prefer: "return=minimal" },
        body: JSON.stringify(payload),
      });
      successMessage.value = "Task updated.";
    } else {
      await request("tasks", {
        method: "POST",
        headers: { Prefer: "return=minimal" },
        body: JSON.stringify(payload),
      });
      successMessage.value = "Task created.";
    }

    resetForm();
    await loadTasks();
  } catch (error) {
    errorMessage.value = `Could not save task: ${error.message}`;
  }
}

function editTask(task) {
  editingId.value = task.id;
  title.value = task.title;
  description.value = task.description || "";
  categoryId.value = String(task.category_id);
  window.scrollTo({ top: 0, behavior: "smooth" });
}

function resetForm() {
  editingId.value = null;
  title.value = "";
  description.value = "";
  categoryId.value = categories.value[0] ? String(categories.value[0].id) : "";
}

async function toggleTask(task) {
  try {
    await request(`tasks?id=eq.${task.id}`, {
      method: "PATCH",
      headers: { Prefer: "return=minimal" },
      body: JSON.stringify({ completed: !task.completed }),
    });
    await loadTasks();
  } catch (error) {
    errorMessage.value = `Could not update task: ${error.message}`;
  }
}

async function deleteTask(task) {
  if (!window.confirm(`Delete "${task.title}"?`)) return;

  try {
    await request(`tasks?id=eq.${task.id}`, {
      method: "DELETE",
      headers: { Prefer: "return=minimal" },
    });
    successMessage.value = "Task deleted.";
    await loadTasks();
  } catch (error) {
    errorMessage.value = `Could not delete task: ${error.message}`;
  }
}

async function createCategory() {
  errorMessage.value = "";
  const name = newCategoryName.value.trim();

  if (!name) {
    errorMessage.value = "Enter a category name.";
    return;
  }

  try {
    await request("categories", {
      method: "POST",
      headers: { Prefer: "return=representation" },
      body: JSON.stringify({ name }),
    });

    newCategoryName.value = "";
    await loadCategories();
    successMessage.value = "Category created.";
  } catch (error) {
    errorMessage.value = `Could not create category: ${error.message}`;
  }
}

const visibleTasks = computed(() => tasks.value);

onMounted(async () => {
  try {
    const response = await fetch(`${baseUrl}config.json`);
    if (!response.ok) throw new Error("Could not load config.json");

    config.value = await response.json();
    await refreshData();
    resetForm();
  } catch (error) {
    errorMessage.value = error.message;
  }
});
</script>

<template>
  <main class="container">
    <header class="page-header">
      <div>
        <p class="eyebrow">VISTULA UNIVERSITY · 71571</p>
        <h1>Task Manager</h1>
        <p class="subtitle">Organise your tasks by category and status.</p>
      </div>
      <nav>
        <a :href="`${baseUrl}statistics.html`">Statistics</a>
      </nav>
    </header>

    <p v-if="errorMessage" class="message error">{{ errorMessage }}</p>
    <p v-if="successMessage" class="message success">{{ successMessage }}</p>

    <section class="panel">
      <h2>{{ editingId === null ? "Create a task" : "Edit task" }}</h2>

      <form @submit.prevent="saveTask">
        <label for="task-title">Title</label>
        <input
          id="task-title"
          v-model="title"
          required
          maxlength="200"
          placeholder="What needs to be done?"
        />

        <label for="task-description">Description</label>
        <textarea
          id="task-description"
          v-model="description"
          rows="3"
          placeholder="Optional details"
        ></textarea>

        <label for="task-category">Category</label>
        <select id="task-category" v-model="categoryId" required>
          <option value="" disabled>Select a category</option>
          <option
            v-for="category in categories"
            :key="category.id"
            :value="String(category.id)"
          >
            {{ category.name }}
          </option>
        </select>

        <div class="form-actions">
          <button type="submit">
            {{ editingId === null ? "Add task" : "Save changes" }}
          </button>
          <button
            v-if="editingId !== null"
            type="button"
            class="secondary"
            @click="resetForm"
          >
            Cancel
          </button>
        </div>
      </form>
    </section>

    <section class="panel">
      <h2>Categories</h2>
      <form class="category-form" @submit.prevent="createCategory">
        <input
          v-model="newCategoryName"
          placeholder="New category name"
          aria-label="New category name"
          maxlength="100"
        />
        <button type="submit">Add category</button>
      </form>
      <div class="chips">
        <span v-for="category in categories" :key="category.id" class="chip">
          {{ category.name }}
        </span>
      </div>
    </section>

    <section class="panel">
      <div class="list-heading">
        <h2>Tasks</h2>
        <button class="secondary" @click="refreshData">Refresh</button>
      </div>

      <div class="filters">
        <label>
          Category
          <select v-model="categoryFilter" @change="loadTasks">
            <option value="all">All categories</option>
            <option
              v-for="category in categories"
              :key="category.id"
              :value="String(category.id)"
            >
              {{ category.name }}
            </option>
          </select>
        </label>

        <label>
          Status
          <select v-model="statusFilter" @change="loadTasks">
            <option value="all">All tasks</option>
            <option value="incomplete">Incomplete</option>
            <option value="completed">Completed</option>
          </select>
        </label>
      </div>

      <p v-if="loading">Loading tasks…</p>
      <p v-else-if="visibleTasks.length === 0" class="empty">
        No tasks match these filters.
      </p>

      <article
        v-for="task in visibleTasks"
        :key="task.id"
        class="task"
        :class="{ done: task.completed }"
      >
        <div class="task-content">
          <h3>{{ task.title }}</h3>
          <p v-if="task.description">{{ task.description }}</p>
          <div class="task-meta">
            <span class="chip">{{
              task.categories?.name || "Uncategorised"
            }}</span>
            <span>{{ task.completed ? "Completed" : "Incomplete" }}</span>
          </div>
        </div>
        <div class="task-actions">
          <button class="secondary" @click="toggleTask(task)">
            {{ task.completed ? "Reopen" : "Complete" }}
          </button>
          <button class="secondary" @click="editTask(task)">Edit</button>
          <button class="danger" @click="deleteTask(task)">Delete</button>
        </div>
      </article>
    </section>

    <footer>Vistula Task Manager Extended · Student ID: 71571</footer>
  </main>
</template>

<style>
:root {
  font-family:
    Inter,
    system-ui,
    -apple-system,
    BlinkMacSystemFont,
    "Segoe UI",
    sans-serif;
  color: #202532;
  background: #f4f6fa;
  font-synthesis: none;
}
* {
  box-sizing: border-box;
}
body {
  margin: 0;
}
button,
input,
textarea,
select {
  font: inherit;
}
.container {
  width: min(900px, calc(100% - 32px));
  margin: 42px auto;
}
.page-header,
.list-heading,
.form-actions,
.task-actions,
.category-form {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}
.page-header {
  margin-bottom: 28px;
}
.eyebrow {
  color: #64748b;
  font-size: 0.75rem;
  letter-spacing: 0.12em;
  font-weight: 700;
}
h1 {
  margin: 4px 0;
  font-size: clamp(2rem, 5vw, 3rem);
}
.subtitle {
  color: #64748b;
  margin-top: 6px;
}
nav a {
  color: #3156b5;
  font-weight: 650;
}
.panel {
  background: white;
  border: 1px solid #e3e7ef;
  border-radius: 14px;
  padding: 22px;
  margin: 18px 0;
  box-shadow: 0 4px 16px #17255408;
}
h2 {
  margin: 0 0 18px;
  font-size: 1.2rem;
}
label {
  display: block;
  font-size: 0.9rem;
  font-weight: 650;
  margin: 12px 0 6px;
}
input,
textarea,
select {
  width: 100%;
  padding: 11px 12px;
  border: 1px solid #d5dbe6;
  border-radius: 8px;
  background: white;
  color: inherit;
}
button {
  border: 0;
  border-radius: 8px;
  padding: 10px 15px;
  background: #3156b5;
  color: white;
  font-weight: 650;
  cursor: pointer;
}
button:hover {
  filter: brightness(0.94);
}
.secondary {
  background: #e9edf5;
  color: #29364d;
}
.danger {
  background: #fae8e8;
  color: #a52c2c;
}
.form-actions {
  justify-content: flex-start;
  margin-top: 16px;
}
.category-form {
  align-items: stretch;
}
.category-form input {
  flex: 1;
}
.chips,
.task-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 12px;
}
.chip {
  background: #edf1fa;
  color: #3a518a;
  border-radius: 999px;
  padding: 5px 10px;
  font-size: 0.8rem;
}
.filters {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  margin-bottom: 18px;
}
.filters label {
  margin: 0;
}
.task {
  display: flex;
  justify-content: space-between;
  gap: 18px;
  align-items: center;
  padding: 16px 0;
  border-top: 1px solid #edf0f5;
}
.task h3 {
  margin: 0 0 6px;
}
.task p {
  color: #64748b;
  margin: 0;
  white-space: pre-wrap;
}
.task.done h3 {
  text-decoration: line-through;
  color: #8992a2;
}
.task-actions {
  flex-wrap: wrap;
  justify-content: flex-end;
}
.message {
  padding: 12px 14px;
  border-radius: 8px;
}
.error {
  background: #fff0f0;
  color: #a52c2c;
}
.success {
  background: #eaf8ef;
  color: #216b3b;
}
.empty,
footer {
  color: #748094;
  text-align: center;
  padding: 20px;
}
footer {
  font-size: 0.85rem;
}
@media (max-width: 640px) {
  .page-header,
  .task {
    align-items: flex-start;
    flex-direction: column;
  }
  .task-actions {
    justify-content: flex-start;
  }
  .filters {
    grid-template-columns: 1fr;
  }
  .category-form {
    flex-direction: column;
  }
}
</style>
