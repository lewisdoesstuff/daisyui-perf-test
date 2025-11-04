<template>
  <main class="bg-base-200 h-screen w-screen flex flex-col">
    <nav class="navbar bg-base-100 gap-2 justify-between">
      <span class="text-xl">daisy-perf-test</span>
      <span>DaisyUI version: {{ version }}</span>
    </nav>
    <div class="p-4 overflow-y-auto">
      <TestList />
    </div>
  </main>
</template>
<script setup lang="ts">
import TestList from './components/TestList.vue';

const version = __DAISYUI_VERSION__;
</script>
