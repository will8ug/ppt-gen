<template>
  <div class="pie-chart-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="chart-container">
      <div class="chart-placeholder pie-chart">
        <div class="chart-title">Pie Chart Placeholder</div>
        <div class="chart-legend">
          <div v-for="(item, index) in slide.content || []" :key="index" class="legend-item">
            <span class="legend-color" :style="{ backgroundColor: getColor(index) }"></span>
            <span class="legend-text">{{ item }}</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { defineProps } from 'vue'

defineProps({
  slide: {
    type: Object,
    required: true
  }
})

const getColor = (index) => {
  const colors = ['#4a90e2', '#50e3c2', '#f5a623', '#d0021b', '#9013fe', '#417505']
  return colors[index % colors.length]
}
</script>

<style scoped>
.pie-chart-layout {
  text-align: center;
}

.pie-chart-layout .slide-title {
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

.pie-chart {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
}

.chart-title {
  font-size: 1.2rem;
  font-weight: bold;
  color: #333;
}

.chart-legend {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  width: 100%;
  max-width: 300px;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.legend-color {
  width: 20px;
  height: 20px;
  border-radius: 50%;
}

.legend-text {
  font-size: 1rem;
  color: #666;
}
</style>