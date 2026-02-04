# TutsTwo Component Manual

## Overview

The `tutsTwo.vue` component is a Vue 3 component that demonstrates fundamental Vue 3 reactivity concepts using TypeScript. It showcases the use of `ref` and `reactive` for managing reactive state.

## Component Structure

### Script Section (`<script lang="ts" setup>`)

The component uses Vue 3's Composition API with TypeScript and the `<script setup>` syntax.

#### Reactive State

1. **Counter using `ref`**
   ```typescript
   const counter = ref(0);
   ```
   - Creates a reactive reference with initial value `0`
   - Access the value using `counter.value`
   - Automatically triggers reactivity when modified

2. **Task object using `reactive`**
   ```typescript
   const task = reactive({
     title: "",
     completed: false,
   });
   ```
   - Creates a reactive object with `title` and `completed` properties
   - Properties can be accessed directly (e.g., `task.title`)
   - Deeply reactive - all nested properties are reactive

#### Methods

1. **Increment Function**
   ```typescript
   const increment = () => counter.value++;
   ```
   - Increments the counter value by 1
   - Automatically triggers UI updates due to reactivity

### Template Section (`<template>`)

The template provides a simple user interface with:

1. **Increment Button**
   ```html
   <button @click="increment">Increment: {{ counter }}</button>
   ```
   - Displays current counter value
   - Calls `increment` function on click
   - Shows real-time counter updates

2. **Task Input Field**
   ```html
   <input type="text" v-model="task.title" placeholder="Task title" />
   ```
   - Two-way data binding with `task.title`
   - Updates reactive state as user types
   - Placeholder text guides user input

3. **Task Display**
   ```html
   <p>Task: {{ task.title }}, completed: {{ task.completed }}</p>
   ```
   - Shows current task state
   - Real-time updates as user types in input
   - Displays both title and completion status

### Style Section (`<style lang="postcss" scoped>`)

- Uses PostCSS for styling
- Scoped styles ensure styles don't leak to other components
- Currently empty - can be customized as needed

## Key Vue 3 Concepts Demonstrated

### 1. `ref` vs `reactive`

- **`ref`**: Best for primitive values (numbers, strings, booleans)
- **`reactive`**: Best for objects and arrays
- **Access**: `ref` requires `.value`, `reactive` properties are accessed directly

### 2. Reactivity System

- Automatic UI updates when state changes
- No manual DOM manipulation required
- Efficient re-rendering with minimal updates

### 3. Two-Way Data Binding

- `v-model` creates seamless synchronization between input and state
- Reduces boilerplate code for form handling

## Usage Instructions

1. **Import the component** in your parent component:
   ```typescript
   import TutsTwo from './components/tutsTwo.vue';
   ```

2. **Register and use** in the template:
   ```html
   <template>
     <TutsTwo />
   </template>
   ```

3. **Interact with the component**:
   - Click the increment button to increase the counter
   - Type in the input field to see real-time task title updates
   - Observe how both `ref` and `reactive` states update the UI

## Learning Objectives

This component is designed to teach:
- Vue 3 Composition API fundamentals
- Reactive state management with `ref` and `reactive`
- Two-way data binding with `v-model`
- Event handling with `@click`
- Template interpolation with `{{ }}`
- TypeScript integration with Vue 3

## Extension Ideas

To enhance this component:
1. Add a toggle button for `task.completed`
2. Implement task addition/removal functionality
3. Add validation for task input
4. Style the component with Tailwind CSS or other styling framework
5. Add computed properties for derived state
6. Implement watchers for side effects

## Troubleshooting

- **Counter not updating**: Ensure you're using `counter.value` in the increment function
- **Input not working**: Verify `v-model` is correctly bound to `task.title`
- **TypeScript errors**: Check that all reactive variables are properly typed

## Dependencies

- Vue 3
- TypeScript
- PostCSS (for styling)

---

*This manual covers the fundamental aspects of the tutsTwo component. For more advanced usage, refer to the Vue 3 official documentation.*
