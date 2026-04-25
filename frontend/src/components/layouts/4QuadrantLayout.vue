<template>
  <div class="quadrant4-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="quadrant4-container">
      <!-- Top-Left Quadrant -->
      <div class="quadrant quadrant-tl">
        <div class="quadrant-header">
          <div class="quadrant-number">1</div>
          <h3 class="quadrant-title">{{ getQuadrantData(0).title }}</h3>
        </div>
        <div class="quadrant-content">
          <ul v-if="getQuadrantData(0).items.length > 0" class="quadrant-items">
            <li v-for="(item, index) in getQuadrantData(0).items" :key="index">{{ item }}</li>
          </ul>
          <div v-else class="quadrant-placeholder">Add content here</div>
        </div>
      </div>
      
      <!-- Top-Right Quadrant -->
      <div class="quadrant quadrant-tr">
        <div class="quadrant-header">
          <div class="quadrant-number">2</div>
          <h3 class="quadrant-title">{{ getQuadrantData(1).title }}</h3>
        </div>
        <div class="quadrant-content">
          <ul v-if="getQuadrantData(1).items.length > 0" class="quadrant-items">
            <li v-for="(item, index) in getQuadrantData(1).items" :key="index">{{ item }}</li>
          </ul>
          <div v-else class="quadrant-placeholder">Add content here</div>
        </div>
      </div>
      
      <!-- Bottom-Left Quadrant -->
      <div class="quadrant quadrant-bl">
        <div class="quadrant-header">
          <div class="quadrant-number">3</div>
          <h3 class="quadrant-title">{{ getQuadrantData(2).title }}</h3>
        </div>
        <div class="quadrant-content">
          <ul v-if="getQuadrantData(2).items.length > 0" class="quadrant-items">
            <li v-for="(item, index) in getQuadrantData(2).items" :key="index">{{ item }}</li>
          </ul>
          <div v-else class="quadrant-placeholder">Add content here</div>
        </div>
      </div>
      
      <!-- Bottom-Right Quadrant -->
      <div class="quadrant quadrant-br">
        <div class="quadrant-header">
          <div class="quadrant-number">4</div>
          <h3 class="quadrant-title">{{ getQuadrantData(3).title }}</h3>
        </div>
        <div class="quadrant-content">
          <ul v-if="getQuadrantData(3).items.length > 0" class="quadrant-items">
            <li v-for="(item, index) in getQuadrantData(3).items" :key="index">{{ item }}</li>
          </ul>
          <div v-else class="quadrant-placeholder">Add content here</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { defineProps } from 'vue'

const props = defineProps({
  slide: {
    type: Object,
    required: true
  }
})

const getQuadrantData = (index) => {
  const quadrantKeys = ['quadrant1', 'quadrant2', 'quadrant3', 'quadrant4']
  const defaultTitles = [
    'Top-Left Quadrant',
    'Top-Right Quadrant',
    'Bottom-Left Quadrant',
    'Bottom-Right Quadrant'
  ]
  
  const quadrantKey = quadrantKeys[index]
  const quadrantData = props.slide.content?.[quadrantKey]
  
  if (!quadrantData) {
    return {
      title: defaultTitles[index] || `Quadrant ${index + 1}`,
      items: []
    }
  }
  
  // If quadrantData contains both title and content separated by newlines
  const lines = quadrantData.split('\n').filter(line => line.trim())
  const title = lines[0] || defaultTitles[index]
  const items = lines.slice(1)
  
  return {
    title: title,
    items: items
  }
}
</script>

<style scoped>
.quadrant4-layout {
  text-align: center;
}

.quadrant4-layout .slide-title {
  margin-bottom: 2rem;
}

.quadrant4-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-template-rows: 1fr 1fr;
  gap: 1rem;
  height: 400px;
  padding: 0 1rem;
}

.quadrant {
  background-color: white;
  border: 1px solid #e9ecef;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  display: flex;
  flex-direction: column;
  padding: 1rem;
  text-align: left;
}

.quadrant-header {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.quadrant-number {
  width: 30px;
  height: 30px;
  background-color: #4a90e2;
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 0.9rem;
}

.quadrant-title {
  font-size: 1.1rem;
  font-weight: bold;
  color: #333;
  margin: 0;
}

.quadrant-content {
  flex: 1;
  overflow-y: auto;
}

.quadrant-items {
  list-style-type: disc;
  list-style-position: inside;
  line-height: 1.6;
  color: #666;
  padding: 0;
  margin: 0;
}

.quadrant-items li {
  margin-bottom: 0.5rem;
}

.quadrant-placeholder {
  color: #999;
  font-style: italic;
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
}
</style>