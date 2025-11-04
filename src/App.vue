<template>
  <main class="bg-base-200 h-screen w-screen flex flex-col">
    <nav class="navbar bg-base-100">
      <span class="text-xl">daisy-perf-test</span>
    </nav>
    <div class="p-4 overflow-y-auto">
      <TestList />
    </div>
  </main>
</template>
<script setup lang="ts">
import TestList from './components/TestList.vue';
</script>
