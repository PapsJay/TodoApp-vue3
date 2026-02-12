<script lang="ts" setup>
// Import Vue's reactive reference function for creating reactive variables
import { ref, computed } from "vue";

const currentFilter = ref<"all" | "active" | "completed">("all");
const filteredTasks = computed(() => {
  switch (currentFilter.value) {
    case "active":
      return tasks.value.filter((t) => !t.completed);
    case "completed":
      return tasks.value.filter((t) => t.completed);
    default:
      return tasks.value;
  }
});
// TypeScript interface defining the structure of a Task object
interface Task {
  id: number; // Unique identifier for the task
  title: string; // The task description/name
  completed: boolean; // Whether the task is completed or not
}

// Reactive array to store all tasks, initialized as empty array
const tasks = ref<Task[]>([]);
// Reactive string to bind to the input field for new tasks
const newTask = ref("");

// Function to add a new task to the tasks array
const addTask = () => {
  // Validate that the input is not empty or just whitespace
  if (!newTask.value.trim()) return;

  // Add new task object to the tasks array with current timestamp as ID
  tasks.value.push({
    id: Date.now(),
    title: newTask.value,
    completed: false,
  });

  // Clear the input field after adding the task
  newTask.value = "";
};
</script>

<template>
  <!-- Text input field bound to newTask reactive variable -->
  <input
    type="text"
    v-model="newTask"
    placeholder="Enter task"
    @keyup.enter="addTask"
  />
  <!-- Button to trigger the addTask function when clicked -->
  <button @click="addTask">Add Task</button>
  <!-- Unordered list to display all tasks -->
  <ul>
    <li v-for="task in tasks" :key="task.id" :class="{ done: task.completed }">
      <input type="checkbox" v-model="task.completed" />
      {{ task.title }}
      <!-- Delete button with emoji that filters out the current task from the array -->
      <button @click="tasks = tasks.filter((t) => t.id !== task.id)">❌</button>
    </li>
  </ul>
</template>

<!-- PostCSS styles scoped to this component only -->
<style lang="postcss" scoped></style>
