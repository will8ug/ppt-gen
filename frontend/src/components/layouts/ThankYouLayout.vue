<template>
  <div class="thank-you-layout">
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
.thank-you-layout {
  min-height: 500px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  background-color: white;
  width: 100%;
  border-radius: 8px;
  padding: 2rem;
  box-sizing: border-box;
}

.thank-you-layout .slide-title {
  font-size: 3.5rem;
  color: #4a90e2;
  margin-bottom: 2rem;
}

.thank-you-layout .slide-content {
  font-size: 1.2rem;
  color: #666;
  line-height: 1.8;
}

.thank-you-layout .slide-content ul {
  list-style-type: none;
  padding: 0;
  margin: 0;
}

.thank-you-layout .slide-content li {
  margin-bottom: 1rem;
}

@media (max-width: 768px) {
  .thank-you-layout .slide-title {
    font-size: 2rem;
  }
}
</style>