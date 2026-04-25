<template>
  <div class="line-chart-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="chart-container">
      <div class="chart-placeholder line-chart">
        <div class="chart-title">Line Chart</div>
        <div class="chart-grid">
          <!-- X and Y axis grid -->
          <div class="chart-lines">
            <!-- Line path placeholder -->
            <svg width="100%" height="250" viewBox="0 0 400 250">
              <!-- Draw grid lines -->
              <line v-for="i in 5" :key="`h-${i}`" 
                    x1="0" y1="${i * 50}" 
                    x2="400" y2="${i * 50}" 
                    stroke="#e9ecef" stroke-width="1" />
              <line v-for="i in 9" :key="`v-${i}`" 
                    x1="${i * 50}" y1="0" 
                    x2="${i * 50}" y2="250" 
                    stroke="#e9ecef" stroke-width="1" />
              
              <!-- Draw each series line -->
              <template v-for="(series, seriesIndex) in processedSeries" :key="seriesIndex">
                <defs>
                  <linearGradient :id="`lineGradient-${seriesIndex}`" x1="0%" y1="0%" x2="100%" y2="0%">
                    <stop offset="0%" :style="{ stopColor: series.color, stopOpacity: 1 }" />
                    <stop offset="100%" :style="{ stopColor: lightenColor(series.color, 20), stopOpacity: 1 }" />
                  </linearGradient>
                </defs>
                <polyline
                  :points="series.points"
                  fill="none"
                  :stroke="`url(#lineGradient-${seriesIndex})`"
                  stroke-width="2"
                />
                <!-- Data points -->
                <circle
                  v-for="(point, pointIndex) in series.points.split(' ')
                  .map(p => ({ x: parseInt(p.split(',')[0]), y: parseInt(p.split(',')[1]) }))"
                  :key="pointIndex"
                  :cx="point.x"
                  :cy="point.y"
                  r="3"
                  :fill="series.color"
                />
              </template>
            </svg>
          </div>
          <!-- Axis labels -->
          <div class="axis-labels">
            <div class="x-axis">
              <div v-for="(item, index) in processedXAxis" :key="index" class="x-label">
                {{ item }}
              </div>
            </div>
            <div class="y-axis">
              <div v-for="(label, index) in processedYAxis" :key="index" class="y-label">
                {{ label }}
              </div>
            </div>
          </div>
        </div>
        <!-- Legend -->
        <div class="chart-legend" v-if="processedSeries.length > 0">
          <div v-for="(series, index) in processedSeries" :key="index" class="legend-item">
            <span class="legend-color" :style="{ backgroundColor: series.color }"></span>
            <span class="legend-label">{{ series.name }}</span>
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

// Helper function to lighten color
const lightenColor = (color, percent) => {
  const num = parseInt(color.replace("#", ""), 16);
  const amt = Math.round(2.55 * percent);
  const R = (num >> 16) + amt;
  const G = (num >> 8 & 0x00FF) + amt;
  const B = (num & 0x0000FF) + amt;
  return "#" + (
    0x1000000 +
    (R < 255 ? (R < 1 ? 0 : R) : 255) * 0x10000 +
    (G < 255 ? (G < 1 ? 0 : G) : 255) * 0x100 +
    (B < 255 ? (B < 1 ? 0 : B) : 255)
  ).toString(16).slice(1);
}

// Process chart data to support both object and array formats
const chartData = computed(() => {
  const content = props.slide?.content || {};
  const result = {
    xAxis: [],
    yAxis: [],
    series: []
  };
  
  // If content is an object with xAxis, yAxis, and series
  if (typeof content === 'object' && content !== null) {
    result.xAxis = content.xAxis || [];
    result.yAxis = content.yAxis || [];
    result.series = content.series || [];
  }
  // If content is an array of "label:value" strings
  else if (Array.isArray(content)) {
    result.xAxis = content.map(item => item.split(':')[0]?.trim() || `Point ${content.indexOf(item) + 1}`);
    const values = content.map(item => parseInt(item.split(':')[1]?.trim() || '0'));
    result.series = [{
      name: 'Data',
      data: values
    }];
  }
  
  return result;
})

// Processed x-axis labels
const processedXAxis = computed(() => {
  return chartData.value.xAxis.length > 0 ? chartData.value.xAxis : ['Week 1', 'Week 2', 'Week 3', 'Week 4', 'Week 5'];
})

// Processed y-axis labels
const processedYAxis = computed(() => {
  return ['100%', '80%', '60%', '40%', '20%', '0%'];
})

// Processed series with colors and points
const processedSeries = computed(() => {
  const colors = ['#4a90e2', '#50e3c2', '#f5a623', '#d0021b', '#9013fe', '#417505'];
  const series = chartData.value.series;
  const xAxis = processedXAxis.value;
  const pointsArray = [];
  
  series.forEach((s, index) => {
    if (!s.data || !Array.isArray(s.data)) return;
    
    const points = [];
    const step = 400 / Math.max(xAxis.length - 1, 1);
    
    // Find min and max values for normalization
    const min = Math.min(...s.data);
    const max = Math.max(...s.data);
    const range = max - min || 1;
    
    s.data.forEach((value, i) => {
      const x = i * step;
      // Normalize y to fit in 200px height (250 total height - padding)
      const normalized = (value - min) / range;
      const y = 200 - normalized * 200;
      points.push(`${x},${y}`);
    });
    
    pointsArray.push({
      name: s.name || `Series ${index + 1}`,
      data: s.data,
      points: points.join(' '),
      color: colors[index % colors.length]
    });
  });
  
  // Fallback series if no data
  if (pointsArray.length === 0) {
    pointsArray.push({
      name: 'Fallback Data',
      data: [0, 20, 40, 60, 80, 100],
      points: '0,200 50,150 100,100 150,180 200,120 250,80 300,140 350,60 400,100',
      color: colors[0]
    });
  }
  
  return pointsArray;
})
</script>

<style scoped>
.line-chart-layout {
  text-align: center;
  background-color: white;
  width: 100%;
  min-height: 500px;
  border-radius: 8px;
  padding: 2rem;
  box-sizing: border-box;
}

.line-chart-layout .slide-title {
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
  max-width: 700px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.line-chart {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.chart-title {
  font-size: 1.2rem;
  font-weight: bold;
  color: #333;
}

.chart-grid {
  position: relative;
  height: 250px;
}

.chart-lines {
  width: 100%;
  height: 100%;
  position: relative;
}

.axis-labels {
  position: relative;
  margin-top: 1rem;
}

.x-axis {
  display: flex;
  justify-content: space-between;
}

.x-label {
  font-size: 0.8rem;
  color: #666;
  white-space: nowrap;
}

.y-axis {
  position: absolute;
  left: -60px;
  top: -250px;
  height: 250px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: flex-end;
}

.y-label {
  font-size: 0.8rem;
  color: #666;
  margin-right: 0.5rem;
}

.chart-legend {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1rem;
  margin-top: 1rem;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
  color: #666;
}

.legend-color {
  width: 12px;
  height: 12px;
  border-radius: 50%;
}

.legend-label {
  white-space: nowrap;
}
</style>