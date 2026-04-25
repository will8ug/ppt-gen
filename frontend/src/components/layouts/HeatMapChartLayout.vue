<template>
  <div class="heat-map-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="chart-container">
      <div class="chart-placeholder heat-map">
        <div class="chart-title">Heat Map Chart Placeholder</div>
        <div class="heat-map-container">
          <div class="heat-map-grid">
            <div 
              v-for="(item, index) in getHeatMapData" 
              :key="index"
              class="heat-map-cell"
              :style="{ 
                backgroundColor: getHeatColor(item.value) 
              }"
            >
              <div class="cell-value">{{ item.value }}</div>
            </div>
          </div>
          <!-- Legend -->
          <div class="heat-map-legend">
            <div class="legend-label">Low</div>
            <div class="legend-gradient">
              <div class="gradient-stop" style="background-color: #50e3c2;"></div>
              <div class="gradient-stop" style="background-color: #4a90e2;"></div>
              <div class="gradient-stop" style="background-color: #f5a623;"></div>
              <div class="gradient-stop" style="background-color: #d0021b;"></div>
            </div>
            <div class="legend-label">High</div>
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

const getHeatMapData = computed(() => {
  const content = slide.value?.content || []
  const data = []
  const gridSize = 5 // 5x5 grid
  
  for (let i = 0; i < gridSize * gridSize; i++) {
    if (i < content.length) {
      const [label, value] = content[i].split(':')
      data.push({
        label: label || `Cell ${i + 1}`,
        value: parseInt(value || '0')
      })
    } else {
      // Generate random values for empty cells
      data.push({
        label: `Cell ${i + 1}`,
        value: Math.floor(Math.random() * 100)
      })
    }
  }
  
  return data
})

const getHeatColor = (value) => {
  // Normalize value to 0-1 range
  const normalized = Math.min(Math.max(value, 0), 100) / 100
  
  // Color gradient from green (low) to red (high)
  let r, g, b
  if (normalized < 0.25) {
    // Green to teal
    r = Math.floor(80 * (1 - normalized * 4))
    g = Math.floor(227 + (255 - 227) * normalized * 4)
    b = Math.floor(194 + (226 - 194) * normalized * 4)
  } else if (normalized < 0.5) {
    // Teal to blue
    r = Math.floor(80 * (1 - (normalized - 0.25) * 4))
    g = Math.floor(255 - (255 - 144) * (normalized - 0.25) * 4)
    b = Math.floor(226)
  } else if (normalized < 0.75) {
    // Blue to orange
    r = Math.floor(80 + (245 - 80) * (normalized - 0.5) * 4)
    g = Math.floor(144 - (144 - 166) * (normalized - 0.5) * 4)
    b = Math.floor(226 - (226 - 35) * (normalized - 0.5) * 4)
  } else {
    // Orange to red
    r = Math.floor(245)
    g = Math.floor(166 - (166 - 0) * (normalized - 0.75) * 4)
    b = Math.floor(35 - (35 - 27) * (normalized - 0.75) * 4)
  }
  
  return `rgb(${r}, ${g}, ${b})`
}
</script>

<style scoped>
.heat-map-layout {
  text-align: center;
}

.heat-map-layout .slide-title {
  margin-bottom: 2rem;
}

.chart-container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 400px;
}

.chart-placeholder {
  background-color: #f8f9fa;
  border-radius: 8px;
  padding: 2rem;
  width: 100%;
  max-width: 600px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.heat-map {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.chart-title {
  font-size: 1.2rem;
  font-weight: bold;
  color: #333;
}

.heat-map-container {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.heat-map-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 5px;
  padding: 1rem;
}

.heat-map-cell {
  aspect-ratio: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 4px;
  transition: transform 0.2s ease;
}

.heat-map-cell:hover {
  transform: scale(1.05);
}

.cell-value {
  font-size: 0.9rem;
  font-weight: bold;
  color: white;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.3);
}

.heat-map-legend {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0 1rem;
}

.legend-label {
  font-size: 0.9rem;
  color: #666;
  min-width: 50px;
}

.legend-gradient {
  flex: 1;
  height: 20px;
  display: flex;
  border-radius: 10px;
  overflow: hidden;
}

.gradient-stop {
  flex: 1;
}
</style>