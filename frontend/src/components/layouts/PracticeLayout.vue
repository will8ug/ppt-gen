<template>
  <div class="practice-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="practice-container">
      <div class="practice-header">
        <div class="practice-icon">📋</div>
        <h3 class="practice-subtitle">{{ slide.subtitle || 'Best Practices' }}</h3>
      </div>
      <div class="practices-grid">
        <div 
          v-for="(practice, index) in practices" 
          :key="index"
          class="practice-item"
        >
          <div class="practice-number">{{ index + 1 }}</div>
          <div class="practice-content">
            <h4 class="practice-title">{{ practice.title }}</h4>
            <p class="practice-description">{{ practice.description }}</p>
          </div>
        </div>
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

const practices = computed(() => {
  const content = props.slide?.content || []
  const practiceItems = []
  
  content.forEach((line, index) => {
    if (typeof line === 'string') {
      // Simple string format ("Practice with description")
      practiceItems.push({
        title: line.trim() || `Practice ${index + 1}`,
        description: ''
      })
    } else if (typeof line === 'object' && line !== null) {
      // Object format with title and description
      practiceItems.push({
        title: line.title || `Practice ${index + 1}`,
        description: line.description || ''
      })
    }
  })
  
  // Fallback if no content
  if (practiceItems.length === 0) {
    return [
      {
        title: 'Plan Ahead',
        description: 'Define clear objectives and requirements before starting'
      },
      {
        title: 'Test Early',
        description: 'Implement testing throughout the development process'
      },
      {
        title: 'Document',
        description: 'Create comprehensive documentation for maintainability'
      },
      {
        title: 'Collaborate',
        description: 'Work closely with team members and stakeholders'
      },
      {
        title: 'Refactor',
        description: 'Continuously improve code quality and architecture'
      },
      {
        title: 'Iterate',
        description: 'Use agile methods to deliver incremental improvements'
      }
    ]
  }
  
  return practiceItems
})
</script>

<style scoped>
.practice-layout {
  text-align: center;
  background-color: white;
  width: 100%;
  min-height: 500px;
  border-radius: 8px;
  padding: 2rem;
  box-sizing: border-box;
}

.practice-layout .slide-title {
  margin-bottom: 1rem;
}

.practice-container {
  padding: 0 1rem;
}

.practice-header {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  margin-bottom: 2rem;
}

.practice-icon {
  font-size: 2rem;
}

.practice-subtitle {
  margin: 0;
  color: #4a90e2;
  font-size: 1.5rem;
}

.practices-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.5rem;
  max-width: 1000px;
  margin: 0 auto;
}

.practice-item {
  display: flex;
  gap: 1rem;
  background-color: white;
  border: 1px solid #e9ecef;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  text-align: left;
}

.practice-number {
  width: 40px;
  height: 40px;
  background-color: #4a90e2;
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 1.1rem;
  flex-shrink: 0;
}

.practice-content {
  flex: 1;
}

.practice-title {
  margin: 0 0 0.5rem 0;
  color: #333;
  font-size: 1.1rem;
}

.practice-description {
  margin: 0;
  color: #666;
  line-height: 1.5;
  font-size: 0.9rem;
}
</style>