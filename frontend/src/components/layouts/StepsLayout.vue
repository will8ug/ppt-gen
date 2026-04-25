<template>
  <div class="steps-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="steps-container">
      <div 
        v-for="(step, index) in steps" 
        :key="index"
        class="step"
      >
        <div class="step-number-container">
          <div class="step-number">{{ index + 1 }}</div>
        </div>
        <div class="step-content">
          <h3 class="step-title">{{ step.title }}</h3>
          <p class="step-description">{{ step.description }}</p>
        </div>
        <!-- Connecting line -->
        <div v-if="index < steps.length - 1" class="connecting-line"></div>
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

const steps = computed(() => {
  const content = props.slide?.content || []
  const stepItems = []
  
  content.forEach((line, index) => {
    if (typeof line === 'string') {
      // Check if line contains a colon (Title: Description format)
      const colonIndex = line.indexOf(':')
      if (colonIndex > 0) {
        const title = line.substring(0, colonIndex).trim()
        const description = line.substring(colonIndex + 1).trim()
        stepItems.push({
          title: title || `Step ${index + 1}`,
          description: description || `Description for step ${index + 1}`
        })
      } else {
        // Simple string format - use as title
        stepItems.push({
          title: line.trim() || `Step ${index + 1}`,
          description: ''
        })
      }
    } else if (typeof line === 'object' && line !== null) {
      // Object format with title and description
      stepItems.push({
        title: line.title || `Step ${index + 1}`,
        description: line.description || ''
      })
    }
  })
  
  // Fallback if no content
  if (stepItems.length === 0) {
    return [
      { title: 'Step 1', description: 'First step description' },
      { title: 'Step 2', description: 'Second step description' },
      { title: 'Step 3', description: 'Third step description' },
      { title: 'Step 4', description: 'Fourth step description' }
    ]
  }
  
  return stepItems
})
</script>

<style scoped>
.steps-layout {
  text-align: center;
  background-color: white;
  width: 100%;
  min-height: 500px;
  border-radius: 8px;
  padding: 2rem;
  box-sizing: border-box;
}

.steps-layout .slide-title {
  margin-bottom: 2rem;
}

.steps-container {
  position: relative;
  padding: 2rem 1rem;
  max-width: 800px;
  margin: 0 auto;
}

.step {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  margin-bottom: 2rem;
  position: relative;
}

.step-number-container {
  flex-shrink: 0;
}

.step-number {
  width: 50px;
  height: 50px;
  background-color: #4a90e2;
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 1.2rem;
  box-shadow: 0 2px 10px rgba(74, 144, 226, 0.3);
}

.step-content {
  text-align: left;
  flex: 1;
}

.step-title {
  margin: 0 0 0.5rem 0;
  color: #333;
  font-size: 1.2rem;
}

.step-description {
  margin: 0;
  color: #666;
  line-height: 1.6;
}

.connecting-line {
  position: absolute;
  left: 25px;
  top: 50px;
  bottom: -2rem;
  width: 2px;
  background-color: #e9ecef;
  z-index: -1;
}

.step:last-child .connecting-line {
  display: none;
}
</style>