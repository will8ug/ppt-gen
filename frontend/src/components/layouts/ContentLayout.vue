<template>
  <div class="content-layout">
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
.content-layout {
  text-align: left;
  background-color: white;
  width: 100%;
  min-height: 500px;
  border-radius: 8px;
  padding: 2rem;
  box-sizing: border-box;
}

.content-layout .slide-content {
  max-width: 800px;
  margin: 0 auto;
}
</style>