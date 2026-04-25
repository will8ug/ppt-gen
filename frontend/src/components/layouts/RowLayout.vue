<template>
  <div class="row-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="rows-container">
      <div 
        v-for="(row, index) in rows" 
        :key="index"
        class="row-item"
        :class="{ 'odd-row': index % 2 !== 0 }"
      >
        <div class="row-content">
          <h3 v-if="row.title" class="row-title">{{ row.title }}</h3>
          <p v-if="row.description" class="row-description">{{ row.description }}</p>
          <ul v-if="row.items && row.items.length > 0" class="row-items">
            <li v-for="(item, itemIndex) in row.items" :key="itemIndex">{{ item }}</li>
          </ul>
        </div>
        <div class="row-icon">{{ row.icon || '📋' }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { defineProps, computed } from 'vue'

const props = defineProps({
  slide: {
    type: Object,
    required: true
  }
})

const rows = computed(() => {
  const content = props.slide?.content || []
  const rowItems = []
  const defaultIcons = ['📋', '📊', '🔧', '🚀', '✅', '🏆', '💡', '🎯']
  
  content.forEach((line, index) => {
    if (typeof line === 'string') {
      // Simple string format ("Item content")
      rowItems.push({
        title: line.trim() || `Row ${index + 1}`,
        description: '',
        items: [],
        icon: defaultIcons[index % defaultIcons.length]
      })
    } else if (typeof line === 'object' && line !== null) {
      // Object format with title, description, and items
      rowItems.push({
        title: line.title || `Row ${index + 1}`,
        description: line.description || '',
        items: line.items || [],
        icon: line.icon || defaultIcons[index % defaultIcons.length]
      })
    }
  })
  
  // Fallback if no content
  if (rowItems.length === 0) {
    return [
      {
        title: 'Row 1',
        description: 'First row description',
        items: ['Item 1', 'Item 2', 'Item 3'],
        icon: '📋'
      },
      {
        title: 'Row 2',
        description: 'Second row description',
        items: ['Item 1', 'Item 2'],
        icon: '📊'
      },
      {
        title: 'Row 3',
        description: 'Third row description',
        items: ['Item 1', 'Item 2', 'Item 3', 'Item 4'],
        icon: '🔧'
      }
    ]
  }
  
  return rowItems
})
</script>

<style scoped>
.row-layout {
  text-align: center;
  background-color: white;
  width: 100%;
  min-height: 500px;
  border-radius: 8px;
  padding: 2rem;
  box-sizing: border-box;
}

.row-layout .slide-title {
  margin-bottom: 2rem;
}

.rows-container {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  padding: 0 1rem;
  max-width: 800px;
  margin: 0 auto;
}

.row-item {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  background-color: white;
  border: 1px solid #e9ecef;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  transition: background-color 0.2s ease;
}

.row-item.odd-row {
  background-color: #f8f9fa;
}

.row-content {
  flex: 1;
  text-align: left;
}

.row-title {
  margin: 0 0 0.5rem 0;
  color: #333;
  font-size: 1.2rem;
}

.row-description {
  margin: 0 0 1rem 0;
  color: #666;
  line-height: 1.5;
}

.row-items {
  list-style-type: disc;
  list-style-position: inside;
  line-height: 1.6;
  color: #666;
  padding: 0;
  margin: 0;
}

.row-items li {
  margin-bottom: 0.3rem;
}

.row-icon {
  font-size: 2rem;
  opacity: 0.8;
  flex-shrink: 0;
}

@media (max-width: 768px) {
  .row-item {
    flex-direction: column;
    text-align: center;
  }
  
  .row-content {
    text-align: center;
  }
}
</style>