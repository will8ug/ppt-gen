<template>
  <div class="list-layout">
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
.list-layout {
  text-align: left;
  background-color: white;
  width: 100%;
  min-height: 500px;
  border-radius: 8px;
  padding: 2rem;
  box-sizing: border-box;
}

.list-layout .slide-content ul {
  list-style: none;
  padding: 0;
}

.list-layout .slide-content li {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  padding-left: 1.5rem;
  position: relative;
}

.list-layout .slide-content li::before {
  content: "•";
  color: #4a90e2;
  font-size: 2rem;
  position: absolute;
  left: 0;
  top: -0.5rem;
}
</style>