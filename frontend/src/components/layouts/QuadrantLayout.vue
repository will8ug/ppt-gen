<template>
  <div class="quadrant-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="quadrant-container">
      <!-- Quadrant 1 -->
      <div class="quadrant quadrant-1">
        <div class="quadrant-title">{{ getQuadrantTitle(0) }}</div>
        <ul v-if="getQuadrantItems(0).length > 0" class="quadrant-items">
          <li v-for="(item, index) in getQuadrantItems(0)" :key="index">{{ item }}</li>
        </ul>
        <div v-else class="quadrant-placeholder">Content here</div>
      </div>
      
      <!-- Quadrant 2 -->
      <div class="quadrant quadrant-2">
        <div class="quadrant-title">{{ getQuadrantTitle(1) }}</div>
        <ul v-if="getQuadrantItems(1).length > 0" class="quadrant-items">
          <li v-for="(item, index) in getQuadrantItems(1)" :key="index">{{ item }}</li>
        </ul>
        <div v-else class="quadrant-placeholder">Content here</div>
      </div>
      
      <!-- Quadrant 3 -->
      <div class="quadrant quadrant-3">
        <div class="quadrant-title">{{ getQuadrantTitle(2) }}</div>
        <ul v-if="getQuadrantItems(2).length > 0" class="quadrant-items">
          <li v-for="(item, index) in getQuadrantItems(2)" :key="index">{{ item }}</li>
        </ul>
        <div v-else class="quadrant-placeholder">Content here</div>
      </div>
      
      <!-- Quadrant 4 -->
      <div class="quadrant quadrant-4">
        <div class="quadrant-title">{{ getQuadrantTitle(3) }}</div>
        <ul v-if="getQuadrantItems(3).length > 0" class="quadrant-items">
          <li v-for="(item, index) in getQuadrantItems(3)" :key="index">{{ item }}</li>
        </ul>
        <div v-else class="quadrant-placeholder">Content here</div>
      </div>
      
      <!-- Center intersection -->
      <div class="quadrant-center">
        <div class="center-title">{{ slide.centerTitle || 'Center Title' }}</div>
      </div>
      
      <!-- Axis labels -->
      <div class="axis-labels">
        <div class="x-axis-label">{{ slide.xAxisLabel || 'X-Axis' }}</div>
        <div class="y-axis-label">{{ slide.yAxisLabel || 'Y-Axis' }}</div>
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

const getQuadrantTitle = (index) => {
  if (!slide.value?.content || index >= slide.value.content.length) {
    return `Quadrant ${index + 1}`
  }
  // Format: "Title: item1, item2, item3"
  const title = slide.value.content[index].split(':')[0] || `Quadrant ${index + 1}`
  return title.trim()
}

const getQuadrantItems = (index) => {
  if (!slide.value?.content || index >= slide.value.content.length) {
    return []
  }
  // Format: "Title: item1, item2, item3"
  const items = slide.value.content[index].split(':')[1] || ''
  return items.split(',').map(item => item.trim()).filter(item => item)
}
</script>

<style scoped>
.quadrant-layout {
  text-align: center;
}

.quadrant-layout .slide-title {
  margin-bottom: 2rem;
}

.quadrant-container {
  position: relative;
  width: 100%;
  max-width: 600px;
  height: 400px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-template-rows: 1fr 1fr;
  gap: 2px;
  background-color: #333;
  border-radius: 8px;
  overflow: hidden;
}

.quadrant {
  background-color: white;
  padding: 1.5rem;
  text-align: left;
  position: relative;
}

.quadrant-title {
  font-weight: bold;
  color: #4a90e2;
  margin-bottom: 1rem;
  font-size: 1.1rem;
  text-align: center;
}

.quadrant-items {
  list-style-position: inside;
  color: #666;
  line-height: 1.5;
}

.quadrant-placeholder {
  color: #999;
  font-style: italic;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.quadrant-center {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 80px;
  height: 80px;
  background-color: white;
  border: 2px solid #333;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
}

.center-title {
  font-weight: bold;
  color: #333;
  font-size: 0.9rem;
  text-align: center;
}

.axis-labels {
  position: relative;
  margin-top: 1rem;
}

.x-axis-label {
  font-size: 1rem;
  color: #666;
  margin-bottom: 0.5rem;
}

.y-axis-label {
  font-size: 1rem;
  color: #666;
  transform: rotate(-90deg);
  position: absolute;
  left: -100px;
  top: -180px;
  white-space: nowrap;
}
</style>