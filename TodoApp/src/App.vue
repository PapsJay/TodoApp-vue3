<script lang="ts" setup>
// Import the Testfile component for use in the template
import Testfile from "./components/Testfile.vue";
import TutsFour from "./components/tutsFour.vue";
// Import the Tutsthree component for use in the template
import Tutsthree from "./components/tutsthree.vue";
// Import statement for TutsTwo component (currently commented out)
// import TutsTwo from "./components/tutsTwo.vue";
</script>

<template>
  <!-- TutsTwo component is currently commented out -->
  <!-- <TutsTwo /> -->
  <!-- Render the Tutsthree component (todo list) -->
  <Tutsthree />
  <!-- Render the Testfile component (another todo list implementation) -->
  <Testfile />
  <TutsFour />
</template>

<!-- PostCSS styles scoped to this component only (currently empty) -->
<style lang="postcss" scoped></style>
