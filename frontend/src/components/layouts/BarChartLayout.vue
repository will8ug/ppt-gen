<template>
  <div class="bar-chart-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="chart-container">
      <div class="chart-placeholder bar-chart">
        <div class="chart-title">{{ chartData.label || 'Bar Chart' }}</div>
        <div class="chart-bars">
          <div v-for="(item, index) in chartData.items" :key="index" class="bar-item">
            <div class="bar-label">{{ item.label || `Item ${index + 1}` }}</div>
            <div class="bar-container">
              <div class="bar" :style="{ 
                width: getBarWidth(item.value), 
                backgroundColor: getColor(index) 
              }"></div>
            </div>
            <div class="bar-value">{{ item.value || '0' }}</div>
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

// Process chart data to support both object and array formats
const chartData = computed(() => {
  const content = props.slide?.content || {};
  const result = {
    items: [],
    label: ''
  };
  
  // If content is an object with categories and data
  if (typeof content === 'object' && content !== null && content.categories && content.data) {
    result.label = content.label || '';
    result.items = content.categories.map((category, index) => ({
      label: category,
      value: content.data[index] || 0
    }));
  }
  // If content is an array of "label:value" strings
  else if (Array.isArray(content)) {
    result.items = content.map(item => {
      const parts = item.split(':');
      return {
        label: parts[0]?.trim() || '',
        value: parseInt(parts[1]?.trim() || '0')
      };
    });
  }
  
  return result;
})

const getColor = (index) => {
  const colors = ['#4a90e2', '#50e3c2', '#f5a623', '#d0021b', '#9013fe', '#417505']
  return colors[index % colors.length]
}

const getBarWidth = (value) => {
  const numValue = parseInt(value || '0');
  // Normalize to 100% width, minimum 10% to be visible
  return `${Math.min(Math.max(numValue, 10), 100)}%`
}
</script>

<style scoped>
.bar-chart-layout {
  text-align: center;
  background-color: white;
  width: 100%;
  min-height: 500px;
  border-radius: 8px;
  padding: 2rem;
  box-sizing: border-box;
}

.bar-chart-layout .slide-title {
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

.bar-chart {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.chart-title {
  font-size: 1.2rem;
  font-weight: bold;
  color: #333;
}

.chart-bars {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.bar-item {
  display: grid;
  grid-template-columns: 80px 1fr 60px;
  align-items: center;
  gap: 1rem;
}

.bar-label {
  font-size: 0.9rem;
  color: #666;
  text-align: right;
}

.bar-container {
  height: 20px;
  background-color: #e9ecef;
  border-radius: 10px;
  overflow: hidden;
}

.bar {
  height: 100%;
  border-radius: 10px;
  transition: width 0.3s ease;
}

.bar-value {
  font-size: 0.9rem;
  color: #333;
  text-align: left;
}
</style>