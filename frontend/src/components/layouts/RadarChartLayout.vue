<template>
  <div class="radar-chart-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="chart-container">
      <div class="chart-placeholder radar-chart">
        <div class="chart-title">Radar Chart</div>
        <div class="radar-container">
          <svg width="100%" height="300" viewBox="0 0 300 300">
            <!-- Radar grid circles -->
            <circle cx="150" cy="150" r="40" fill="none" stroke="#e9ecef" stroke-width="2" />
            <circle cx="150" cy="150" r="80" fill="none" stroke="#e9ecef" stroke-width="2" />
            <circle cx="150" cy="150" r="120" fill="none" stroke="#e9ecef" stroke-width="2" />
            
            <!-- Radar grid lines -->
            <line v-for="i in processedData.dimensions.length" :key="i" 
                  x1="150" y1="150" 
                  :x2="150 + 120 * Math.cos((i - 1) * 2 * Math.PI / processedData.dimensions.length)" 
                  :y2="150 + 120 * Math.sin((i - 1) * 2 * Math.PI / processedData.dimensions.length)" 
                  stroke="#e9ecef" 
                  stroke-width="2" 
            />
            
            <!-- Data polygon -->
            <polygon
              :points="getRadarPoints"
              fill="#4a90e2"
              fill-opacity="0.3"
              stroke="#4a90e2"
              stroke-width="2"
            />
            
            <!-- Data points -->
            <circle
              v-for="(point, index) in getRadarPoints.split(' ')
              .map(p => ({ x: parseInt(p.split(',')[0]), y: parseInt(p.split(',')[1]) }))"
              :key="index"
              :cx="point.x"
              :cy="point.y"
              r="4"
              fill="#333"
            />
            
            <!-- Labels -->
            <text
              v-for="(dimension, index) in processedData.dimensions"
              :key="index"
              :x="150 + 140 * Math.cos((index) * 2 * Math.PI / processedData.dimensions.length)"
              :y="150 + 140 * Math.sin((index) * 2 * Math.PI / processedData.dimensions.length)"
              text-anchor="middle"
              font-size="12"
              fill="#666"
            >
              {{ dimension }}
            </text>
          </svg>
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

// Process radar chart data to support both object and array formats
const processedData = computed(() => {
  const content = props.slide?.content || {};
  const result = {
    dimensions: [],
    data: []
  };
  
  // If content is an object with dimensions and data
  if (typeof content === 'object' && content !== null) {
    result.dimensions = content.dimensions || [];
    result.data = content.data || [];
  }
  // If content is an array of "label:value" strings
  else if (Array.isArray(content)) {
    content.forEach(item => {
      const parts = item.split(':');
      if (parts.length >= 2) {
        result.dimensions.push(parts[0]?.trim() || `Dimension ${result.dimensions.length + 1}`);
        result.data.push(parseInt(parts[1]?.trim() || '50'));
      }
    });
  }
  
  // Fallback if no dimensions
  if (result.dimensions.length === 0) {
    result.dimensions = ['进度', '成本', '质量', '风险', '团队协作', '客户满意度'];
    result.data = [70, 75, 90, 80, 85, 90];
  }
  
  return result;
})

const getRadarPoints = computed(() => {
  const dimensions = processedData.value.dimensions;
  const data = processedData.value.data;
  const points = [];
  const numItems = dimensions.length;
  
  for (let i = 0; i < numItems; i++) {
    const value = data[i] || 50;
    const angle = (i - 0.5) * 2 * Math.PI / numItems; // Start from top
    // Normalize radius from 0-120
    const radius = (value / 100) * 120;
    const x = 150 + radius * Math.cos(angle);
    const y = 150 + radius * Math.sin(angle);
    points.push(`${x},${y}`);
  }
  
  return points.join(' ');
})
</script>

<style scoped>
.radar-chart-layout {
  text-align: center;
  background-color: white;
  width: 100%;
  min-height: 500px;
  border-radius: 8px;
  padding: 2rem;
  box-sizing: border-box;
}

.radar-chart-layout .slide-title {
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

.radar-chart {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.chart-title {
  font-size: 1.2rem;
  font-weight: bold;
  color: #333;
}

.radar-container {
  width: 100%;
  height: 300px;
}
</style>