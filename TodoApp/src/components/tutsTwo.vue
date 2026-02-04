<script lang="ts" setup>
import { ref, reactive } from "vue";

const counter = ref(0);
const task = reactive({
  title: "",
  completed: false,
});

const increment = () => counter.value++;
</script>

<template>
  <div>
    <button @click="increment">Increment: {{ counter }}</button>
    <input type="text" v-model="task.title" placeholder="Task title" />
    <p>Task: {{ task.title }}, completed: {{ task.completed }}</p>
  </div>
</template>

<style lang="postcss" scoped></style>
