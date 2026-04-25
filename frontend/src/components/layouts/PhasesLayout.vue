<template>
  <div class="phases-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="phases-container">
      <div 
        v-for="(phase, index) in phases" 
        :key="index"
        class="phase"
        :style="{ borderColor: getPhaseColor(index) }"
      >
        <div class="phase-header">
          <div class="phase-icon" :style="{ backgroundColor: getPhaseColor(index) }">
            {{ phase.icon || '📌' }}
          </div>
          <h3 class="phase-title">{{ phase.title }}</h3>
        </div>
        <div class="phase-content">
          <p class="phase-description">{{ phase.description }}</p>
        </div>
        <div class="phase-timeline">
          <div class="timeline-marker"></div>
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

const phases = computed(() => {
  const content = props.slide?.content || []
  const phaseItems = []
  const defaultIcons = ['📌', '📊', '🔧', '🚀', '✅', '🏁']
  
  content.forEach((line, index) => {
    if (typeof line === 'string') {
      // Simple string format ("1. Phase Name ✅")
      const phaseText = line.trim()
      phaseItems.push({
        title: phaseText || `Phase ${index + 1}`,
        description: '',
        icon: defaultIcons[index % defaultIcons.length]
      })
    } else if (typeof line === 'object' && line !== null) {
      // Object format with title and description
      phaseItems.push({
        title: line.title || `Phase ${index + 1}`,
        description: line.description || '',
        icon: line.icon || defaultIcons[index % defaultIcons.length]
      })
    }
  })
  
  // Fallback if no content
  if (phaseItems.length === 0) {
    return [
      { title: 'Planning', description: 'Define requirements and create roadmap', icon: '📌' },
      { title: 'Analysis', description: 'Gather data and analyze needs', icon: '📊' },
      { title: 'Implementation', description: 'Develop and build solution', icon: '🔧' },
      { title: 'Deployment', description: 'Release to production', icon: '🚀' },
      { title: 'Evaluation', description: 'Review and optimize performance', icon: '✅' }
    ]
  }
  
  return phaseItems
})

const getPhaseColor = (index) => {
  const colors = ['#4a90e2', '#50e3c2', '#f5a623', '#9013fe', '#417505', '#d0021b']
  return colors[index % colors.length]
}
</script>

<style scoped>
.phases-layout {
  text-align: center;
  background-color: white;
  width: 100%;
  min-height: 500px;
  border-radius: 8px;
  padding: 2rem;
  box-sizing: border-box;
}

.phases-layout .slide-title {
  margin-bottom: 2rem;
}

.phases-container {
  display: flex;
  gap: 1rem;
  padding: 0 1rem;
  overflow-x: auto;
  min-height: 300px;
}

.phase {
  min-width: 200px;
  background-color: white;
  border: 2px solid;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  padding: 1rem;
  display: flex;
  flex-direction: column;
  text-align: center;
  flex-shrink: 0;
}

.phase-header {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.phase-icon {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  color: white;
}

.phase-title {
  margin: 0;
  font-size: 1.1rem;
  color: #333;
}

.phase-content {
  flex: 1;
}

.phase-description {
  margin: 0;
  color: #666;
  line-height: 1.5;
  font-size: 0.9rem;
}

.phase-timeline {
  margin-top: 1rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

.timeline-marker {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background-color: currentColor;
}

/* Hide timeline marker for last phase */
.phase:last-child .timeline-marker {
  display: none;
}
</style>