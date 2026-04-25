<template>
  <div class="two-col-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="two-col-container">
      <!-- Left Column -->
      <div class="column column-left">
        <div v-if="slide.content.left && slide.content.left.length > 0" class="column-content">
          <ul class="column-list">
            <li v-for="(item, index) in slide.content.left" :key="index">{{ item }}</li>
          </ul>
        </div>
        <div v-else class="column-placeholder">
          <p>Left column content</p>
        </div>
      </div>
      
      <!-- Right Column -->
      <div class="column column-right">
        <div v-if="slide.content.right && slide.content.right.length > 0" class="column-content">
          <ul class="column-list">
            <li v-for="(item, index) in slide.content.right" :key="index">{{ item }}</li>
          </ul>
        </div>
        <div v-else class="column-placeholder">
          <p>Right column content</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  slide: {
    type: Object,
    required: true
  }
})
</script>

<style scoped>
.two-col-layout {
  text-align: center;
  background-color: white;
  width: 100%;
  min-height: 500px;
  border-radius: 8px;
  padding: 2rem;
  box-sizing: border-box;
}

.two-col-layout .slide-title {
  margin-bottom: 2rem;
}

.two-col-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  padding: 0 1rem;
  text-align: left;
}

.column {
  background-color: #f8f9fa;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
}

.column-list {
  list-style-type: disc;
  list-style-position: inside;
  line-height: 1.6;
  color: #666;
  padding: 0;
  margin: 0;
}

.column-list li {
  margin-bottom: 0.5rem;
}

.column-placeholder {
  color: #999;
  font-style: italic;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

@media (max-width: 768px) {
  .two-col-container {
    grid-template-columns: 1fr;
  }
}
</style>