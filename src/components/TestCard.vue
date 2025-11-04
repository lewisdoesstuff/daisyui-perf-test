<template>
  <div class="card bg-base-300 w-md">
    <div class="card-body">
      <h2 class="card-title">Test Card</h2>
      <p>This is a test card component.</p>
      <p
        class="tooltip tooltip-top underline decoration-dotted cursor-help w-fit"
        data-tip="Example tooltip"
      >
        UUID: <span class="text-primary">{{ uuid }}</span>
      </p>
      <div class="card-actions justify-end">
        <button class="btn btn-primary">Action</button>
      </div>
    </div>
  </div>
</template>
<script setup lang="ts">
defineProps<{
  uuid: string;
}>();
</script>
