<template>
  <div class="qa-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="slide-content">
      <ul v-if="slide.content">
        <li v-for="(item, index) in slide.content" :key="index">
          {{ item }}
        </li>
      </ul>
    </div>
  </div>
</template>

<script setup>
import { defineProps } from 'vue'

defineProps({
  slide: {
    type: Object,
    required: true
  }
})
</script>

<style scoped>
.qa-layout {
  text-align: center;
}

.qa-layout .slide-title {
  font-size: 3rem;
  color: #4a90e2;
}

@media (max-width: 768px) {
  .qa-layout .slide-title {
    font-size: 2rem;
  }
}
</style>