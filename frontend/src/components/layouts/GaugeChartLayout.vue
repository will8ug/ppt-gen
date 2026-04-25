<template>
  <div class="gauge-chart-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="chart-container">
      <div class="chart-placeholder gauge-chart">
        <div class="chart-title">{{ processedData.label || 'Gauge Chart' }}</div>
        <div class="gauge-container">
          <svg width="100%" height="250" viewBox="0 0 200 200">
            <!-- Gauge background arc -->
            <path
              d="M 50,100 A 50,50 0 0,1 150,100"
              fill="none"
              stroke="#e9ecef"
              stroke-width="20"
            />
            <!-- Gauge progress arc -->
            <path
              :d="getProgressPath"
              fill="none"
              stroke="#4a90e2"
              stroke-width="20"
            />
            <!-- Center circle -->
            <circle cx="100" cy="100" r="15" fill="#4a90e2" />
            <!-- Needle -->
            <line
              x1="100"
              y1="100"
              :x2="100 + 40 * Math.cos(getNeedleAngle)"
              :y2="100 + 40 * Math.sin(getNeedleAngle)"
              stroke="#333"
              stroke-width="2"
            />
            <!-- Value text -->
            <text
              x="100"
              y="120"
              text-anchor="middle"
              font-size="24"
              font-weight="bold"
              fill="#333"
            >
              {{ getGaugeValue }}%
            </text>
            <!-- Label -->
            <text
              v-if="processedData.label"
              x="100"
              y="160"
              text-anchor="middle"
              font-size="14"
              fill="#666"
            >
              {{ processedData.label }}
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

// Process gauge chart data to support both object and array formats
const processedData = computed(() => {
  const content = props.slide?.content || {};
  const result = {
    value: 50,
    min: 0,
    max: 100,
    label: ''
  };
  
  if (typeof content === 'object' && content !== null) {
    // Object format with value, min, max, and label
    result.value = parseInt(content.value || '50');
    result.min = parseInt(content.min || '0');
    result.max = parseInt(content.max || '100');
    result.label = content.label || '';
  } else if (Array.isArray(content)) {
    // Legacy array format
    if (content.length > 0) {
      const firstItem = content[0];
      if (typeof firstItem === 'string') {
        const parts = firstItem.split(':');
        if (parts.length >= 2) {
          result.label = parts[0]?.trim() || '';
          result.value = parseInt(parts[1]?.trim() || '50');
        }
      }
    }
  }
  
  return result;
})

const getGaugeValue = computed(() => {
  const value = processedData.value.value;
  const min = processedData.value.min;
  const max = processedData.value.max;
  
  // Normalize value to percentage based on min/max
  const normalized = ((value - min) / (max - min)) * 100;
  return Math.min(Math.max(normalized, 0), 100);
})

const getNeedleAngle = computed(() => {
  // Convert percentage (0-100) to angle (Math.PI to -Math.PI)
  return Math.PI - (getGaugeValue.value / 100) * 2 * Math.PI;
})

const getProgressPath = computed(() => {
  const angle = getNeedleAngle.value;
  const x = 100 + 50 * Math.cos(angle);
  const y = 100 + 50 * Math.sin(angle);
  const largeArcFlag = getGaugeValue.value > 50 ? 1 : 0;
  return `M 50,100 A 50,50 0 ${largeArcFlag},1 ${x},${y}`;
})
</script>

<style scoped>
.gauge-chart-layout {
  text-align: center;
  background-color: white;
  width: 100%;
  min-height: 500px;
  border-radius: 8px;
  padding: 2rem;
  box-sizing: border-box;
}

.gauge-chart-layout .slide-title {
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
  max-width: 400px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.gauge-chart {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.chart-title {
  font-size: 1.2rem;
  font-weight: bold;
  color: #333;
}

.gauge-container {
  width: 100%;
  height: 250px;
}
</style>