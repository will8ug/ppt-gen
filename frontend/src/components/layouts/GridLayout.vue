<template>
  <div class="grid-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="grid-container" :class="`grid-${getGridColumns}-columns`">
      <div 
        v-for="(item, index) in gridItems" 
        :key="index"
        class="grid-item"
      >
        <div class="item-icon">{{ item.icon || '📦' }}</div>
        <h3 class="item-title">{{ item.title }}</h3>
        <p class="item-description">{{ item.description }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { defineProps, computed } from 'vue'

defineProps({
  slide: {
    type: Object,
    required: true
  }
})

const gridItems = computed(() => {
  const content = slide.value?.content || []
  const items = []
  const defaultIcons = ['📦', '📊', '🔧', '🚀', '✅', '📚', '🔍', '🎯']
  
  // Format: "Title: Description"
  content.forEach((line, index) => {
    const [title, description] = line.split(':').map(s => s.trim())
    items.push({
      title: title || `Item ${index + 1}`,
      description: description || `Description for item ${index + 1}`,
      icon: defaultIcons[index % defaultIcons.length]
    })
  })
  
  // Fallback if no content
  if (items.length === 0) {
    return [
      { title: 'Item 1', description: 'Description 1', icon: '📦' },
      { title: 'Item 2', description: 'Description 2', icon: '📊' },
      { title: 'Item 3', description: 'Description 3', icon: '🔧' },
      { title: 'Item 4', description: 'Description 4', icon: '🚀' },
      { title: 'Item 5', description: 'Description 5', icon: '✅' },
      { title: 'Item 6', description: 'Description 6', icon: '📚' }
    ]
  }
  
  return items
})

const getGridColumns = computed(() => {
  const itemCount = gridItems.value.length
  if (itemCount <= 3) return 3
  if (itemCount <= 4) return 4
  if (itemCount <= 6) return 3
  return 4 // Default to 4 columns for more items
})
</script>

<style scoped>
.grid-layout {
  text-align: center;
}

.grid-layout .slide-title {
  margin-bottom: 2rem;
}

.grid-container {
  display: grid;
  gap: 1.5rem;
  padding: 0 1rem;
  max-width: 1000px;
  margin: 0 auto;
}

.grid-3-columns {
  grid-template-columns: repeat(3, 1fr);
}

.grid-4-columns {
  grid-template-columns: repeat(4, 1fr);
}

.grid-item {
  background-color: white;
  border: 1px solid #e9ecef;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  text-align: center;
  transition: transform 0.2s ease;
}

.grid-item:hover {
  transform: translateY(-5px);
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
}

.item-icon {
  font-size: 2.5rem;
  margin-bottom: 1rem;
  opacity: 0.8;
}

.item-title {
  margin: 0 0 0.5rem 0;
  color: #333;
  font-size: 1.1rem;
}

.item-description {
  margin: 0;
  color: #666;
  line-height: 1.5;
  font-size: 0.9rem;
}

@media (max-width: 768px) {
  .grid-3-columns,
  .grid-4-columns {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 480px) {
  .grid-3-columns,
  .grid-4-columns {
    grid-template-columns: 1fr;
  }
}
</style>