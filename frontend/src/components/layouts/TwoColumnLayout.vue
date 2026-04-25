<template>
  <div class="two-column-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="columns-container">
      <div class="column">
        <ul v-if="slide.content">
          <li v-for="(item, index) in slide.content" :key="index">
            {{ item }}
          </li>
        </ul>
      </div>
      <div class="column">
        <!-- Second column content can be added here -->
        <div class="placeholder">
          <p>Additional content</p>
        </div>
      </div>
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
.two-column-layout {
  text-align: left;
}

.two-column-layout .slide-title {
  text-align: center;
  margin-bottom: 2rem;
}

.columns-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
}

.column {
  padding: 1rem;
}

.placeholder {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
  background-color: #f0f0f0;
  border-radius: 8px;
  color: #666;
}

@media (max-width: 768px) {
  .columns-container {
    grid-template-columns: 1fr;
  }
}
</style>