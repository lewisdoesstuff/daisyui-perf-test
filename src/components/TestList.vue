<template>
  <div class="flex flex-col gap-2">
    <div class="flex self-end items-center gap-2">
      <span class="badge badge-sm badge-info">Total Cards: {{ cards.length }}</span>
      <button class="btn btn-sm btn-primary" @click="onAddCard">Add Card</button>
      <button class="btn btn-sm btn-secondary" @click="onRemoveCard" :disabled="cards.length === 0">
        Remove Card
      </button>
      <button class="btn btn-sm btn-accent" @click="onAddRandomPos">Add at Random Pos</button>
      <button class="btn btn-sm btn-info" @click="onShuffle">Shuffle</button>
    </div>
    <div class="flex gap-4">
      <TransitionGroup
        name="list"
        tag="div"
        class="flex flex-col gap-2 overflow-y-auto max-h-[80vh] w-fit"
      >
        <TestCard v-for="uuid in cards" :key="uuid" :uuid="uuid" />
      </TransitionGroup>
      <div class="flex flex-col gap-2">
        <h3 class="text-lg font-semibold">Test Instructions</h3>
        <ol class="list-decimal list-inside marker:text-accent">
          <li>Open Chrome DevTools and go to the Performance tab.</li>
          <li>In the options, enable "Enable CSS selector stats (slow)"</li>
          <li>
            Record a performance profile, then interact with the buttons to add, remove, and shuffle
            cards.
          </li>
          <li>
            Stop the recording and select one of the
            <span class="text-primary">Recalculate Style</span> events
          </li>
          <li>
            Choose "Selector stats" from the bottom pane to see the CSS selector performance data.
          </li>
          <li>Adjust the <code>daisyui</code> version, then try again</li>
        </ol>
      </div>
    </div>
  </div>
</template>
<script setup lang="ts">
import { ref, onMounted } from 'vue';
import TestCard from './TestCard.vue';

const cards = ref<string[]>([]);

const onAddCard = () => {
  cards.value.push(crypto.randomUUID());
};

const onRemoveCard = () => {
  cards.value.pop();
};

const onAddRandomPos = () => {
  const pos = Math.floor(Math.random() * (cards.value.length + 1));
  cards.value.splice(pos, 0, crypto.randomUUID());
};

const onShuffle = () => {
  for (let i = cards.value.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [cards.value[i], cards.value[j]] = [cards.value[j], cards.value[i]];
  }
};

onMounted(() => {
  for (let i = 0; i < 100; i++) {
    onAddCard();
  }
});
</script>
<style>
.list-move,
.list-enter-active,
.list-leave-active {
  transition: all 0.5s ease;
}

.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(300px);
}
</style>
