<template>
  <div class="swimlane-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="swimlane-container">
      <div class="swimlane-header">
        <div v-for="(lane, index) in swimlanes" :key="index" class="lane-header">
          {{ lane.title || `Lane ${index + 1}` }}
        </div>
      </div>
      <div class="swimlane-body">
        <div v-for="(lane, laneIndex) in swimlanes" :key="laneIndex" class="lane">
          <div v-for="(item, itemIndex) in lane.items" :key="itemIndex" class="swimlane-item">
            <div class="item-content">
              <div class="item-title">{{ item.title || `Item ${itemIndex + 1}` }}</div>
              <div class="item-description">{{ item.description || 'Description' }}</div>
            </div>
          </div>
        </div>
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

const swimlanes = computed(() => {
  const content = slide.value?.content || []
  const lanes = []
  
  // Split content into swimlanes (each line is a lane with items separated by '|')
  content.forEach((line, index) => {
    const [title, ...items] = line.split('|').map(s => s.trim())
    lanes.push({
      title: title || `Lane ${index + 1}`,
      items: items.map((item, itemIndex) => {
        const [itemTitle, itemDesc] = item.split(':').map(s => s.trim())
        return {
          title: itemTitle || `Item ${itemIndex + 1}`,
          description: itemDesc || 'Description'
        }
      })
    })
  })
  
  // Fallback if no content
  if (lanes.length === 0) {
    return [
      {
        title: 'Lane 1',
        items: [
          { title: 'Item 1', description: 'Description 1' },
          { title: 'Item 2', description: 'Description 2' },
          { title: 'Item 3', description: 'Description 3' }
        ]
      },
      {
        title: 'Lane 2',
        items: [
          { title: 'Item 1', description: 'Description 1' },
          { title: 'Item 2', description: 'Description 2' }
        ]
      },
      {
        title: 'Lane 3',
        items: [
          { title: 'Item 1', description: 'Description 1' },
          { title: 'Item 2', description: 'Description 2' },
          { title: 'Item 3', description: 'Description 3' }
        ]
      }
    ]
  }
  
  return lanes
})
</script>

<style scoped>
.swimlane-layout {
  text-align: center;
}

.swimlane-layout .slide-title {
  margin-bottom: 2rem;
}

.swimlane-container {
  background-color: #f8f9fa;
  border-radius: 8px;
  padding: 1rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.swimlane-header {
  display: flex;
  border-bottom: 2px solid #e9ecef;
  padding-bottom: 0.5rem;
  margin-bottom: 0.5rem;
}

.lane-header {
  flex: 1;
  font-weight: bold;
  color: #333;
  padding: 0.5rem;
  border-right: 1px solid #e9ecef;
}

.lane-header:last-child {
  border-right: none;
}

.swimlane-body {
  display: flex;
  min-height: 300px;
}

.lane {
  flex: 1;
  border-right: 1px solid #e9ecef;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  padding: 0.5rem;
}

.lane:last-child {
  border-right: none;
}

.swimlane-item {
  background-color: white;
  border: 1px solid #dee2e6;
  border-radius: 4px;
  padding: 1rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
  text-align: left;
}

.item-title {
  font-weight: bold;
  color: #4a90e2;
  margin-bottom: 0.5rem;
}

.item-description {
  color: #666;
  font-size: 0.9rem;
}
</style>