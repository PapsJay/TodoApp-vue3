<script setup lang="ts">
import { ref } from "vue";

interface Task {
  id: number;
  title: string;
  completed: boolean;
}
const tasks = ref<Task[]>([]);
const newTask = ref("");

const addTask = () => {
  if (!newTask.value.trim()) return;
  tasks.value.push({ id: Date.now(), title: newTask.value, completed: false });
  newTask.value = "";
};
</script>

<template>
  <input v-model="newTask" placeholder="Enter task" @keyup.enter="addTask" />
  <button @click="addTask">Add Task</button>
  <ul>
    <li v-for="task in tasks" :key="task.id">{{ task.title }}</li>
  </ul>
</template>
