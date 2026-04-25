<template>
  <div class="explain-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="explain-container">
      <div class="main-content">
        <p v-if="slide.content && slide.content.length > 0" class="explanation-text">
          {{ slide.content[0] }}
        </p>
        <div v-else class="placeholder-text">
          <p>Detailed explanation content will appear here.</p>
        </div>
      </div>
      <div class="visual-aid">
        <div class="visual-container">
          <div class="visual-icon">📊</div>
          <div class="visual-title">Visual Aid</div>
          <div class="visual-description">Supplementary diagram or illustration</div>
        </div>
      </div>
      <div class="key-points">
        <h3 class="key-points-title">Key Points</h3>
        <ul v-if="slide.content && slide.content.length > 1" class="key-points-list">
          <li v-for="(item, index) in slide.content.slice(1)" :key="index" class="key-point">
            <span class="point-bullet">•</span>
            <span class="point-text">{{ item }}</span>
          </li>
        </ul>
        <div v-else class="placeholder-points">
          <div v-for="i in 3" :key="i" class="key-point placeholder">
            <span class="point-bullet">•</span>
            <span class="point-text">Key point {{ i }}</span>
          </div>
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
.explain-layout {
  text-align: center;
}

.explain-layout .slide-title {
  margin-bottom: 2rem;
}

.explain-container {
  display: grid;
  grid-template-columns: 1fr 250px;
  grid-template-rows: auto 1fr;
  gap: 1.5rem;
  padding: 0 1rem;
  max-width: 900px;
  margin: 0 auto;
  text-align: left;
}

.main-content {
  grid-column: 1;
  grid-row: 1 / 3;
  background-color: white;
  border-radius: 8px;
  padding: 2rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
}

.explanation-text {
  font-size: 1.1rem;
  line-height: 1.8;
  color: #333;
  margin: 0;
}

.visual-aid {
  grid-column: 2;
  grid-row: 1;
  background-color: #f8f9fa;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  display: flex;
  align-items: center;
  justify-content: center;
}

.visual-container {
  text-align: center;
}

.visual-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
  opacity: 0.7;
}

.visual-title {
  font-weight: bold;
  color: #4a90e2;
  margin-bottom: 0.5rem;
  font-size: 1.1rem;
}

.visual-description {
  color: #666;
  font-size: 0.9rem;
}

.key-points {
  grid-column: 2;
  grid-row: 2;
  background-color: white;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
}

.key-points-title {
  margin: 0 0 1rem 0;
  color: #333;
  font-size: 1.1rem;
}

.key-points-list {
  padding: 0;
  margin: 0;
}

.key-point {
  display: flex;
  align-items: flex-start;
  gap: 0.5rem;
  margin-bottom: 1rem;
  line-height: 1.5;
}

.point-bullet {
  color: #4a90e2;
  font-weight: bold;
  font-size: 1.2rem;
  margin-top: 0.2rem;
}

.point-text {
  color: #666;
  flex: 1;
}

.placeholder-text, .placeholder-points {
  color: #999;
  font-style: italic;
}

.key-point.placeholder {
  color: #ccc;
}

@media (max-width: 768px) {
  .explain-container {
    grid-template-columns: 1fr;
    grid-template-rows: auto auto auto;
  }
  
  .main-content {
    grid-column: 1;
    grid-row: 1;
  }
  
  .visual-aid {
    grid-column: 1;
    grid-row: 2;
  }
  
  .key-points {
    grid-column: 1;
    grid-row: 3;
  }
}
</style>