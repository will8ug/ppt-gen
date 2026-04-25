<template>
  <div class="pie-chart-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="chart-container">
      <div class="chart-placeholder pie-chart">
        <div ref="chartRef" class="chart-content"></div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { defineProps, onMounted, onUnmounted, ref, computed } from 'vue'
import * as echarts from 'echarts'

const props = defineProps({
  slide: {
    type: Object,
    required: true
  }
})

const chartRef = ref(null)
let chartInstance = null

// Process pie chart data from various formats
const processedData = computed(() => {
  const content = props.slide?.content || []
  const chartData = []
  
  if (Array.isArray(content)) {
    // Handle array format: ["label: value%", "label: value%"]
    content.forEach(item => {
      if (typeof item === 'string') {
        const parts = item.split(':').map(s => s.trim())
        if (parts.length >= 2) {
          const name = parts[0]
          const value = parseFloat(parts[1])
          if (!isNaN(value)) {
            chartData.push({ name, value })
          }
        }
      } else if (typeof item === 'object' && item !== null) {
        // Handle object format: { name: "label", value: number }
        if (item.name && typeof item.value === 'number') {
          chartData.push(item)
        }
      }
    })
  } else if (typeof content === 'object' && content !== null) {
    // Handle single object with data array
    if (Array.isArray(content.data)) {
      content.data.forEach(item => {
        if (item.name && typeof item.value === 'number') {
          chartData.push(item)
        }
      })
    }
  }
  
  // Fallback data if none provided
  if (chartData.length === 0) {
    chartData.push(
      { name: '高风险', value: 20 },
      { name: '中风险', value: 40 },
      { name: '低风险', value: 40 }
    )
  }
  
  return chartData
})

// Chart colors
const chartColors = ['#4a90e2', '#50e3c2', '#f5a623', '#d0021b', '#9013fe', '#417505']

// Initialize chart
onMounted(() => {
  if (chartRef.value) {
    // Initialize chart instance
    chartInstance = echarts.init(chartRef.value)
    
    // Set chart options
    const options = {
      tooltip: {
        trigger: 'item',
        formatter: '{a} <br/>{b}: {c}% ({d}%)'
      },
      legend: {
        orient: 'vertical',
        right: 10,
        top: 'center',
        textStyle: {
          fontSize: 12,
          color: '#666'
        }
      },
      series: [
        {
          name: props.slide.title,
          type: 'pie',
          radius: ['40%', '70%'],
          avoidLabelOverlap: false,
          itemStyle: {
            borderRadius: 10,
            borderColor: '#fff',
            borderWidth: 2
          },
          label: {
            show: true,
            formatter: '{b}: {c}%',
            fontSize: 12
          },
          emphasis: {
            label: {
              show: true,
              fontSize: '14',
              fontWeight: 'bold'
            }
          },
          labelLine: {
            show: true
          },
          data: processedData.value,
          color: chartColors
        }
      ]
    }
    
    // Set options and render chart
    chartInstance.setOption(options)
    
    // Handle window resize
    window.addEventListener('resize', handleResize)
  }
})

// Handle chart resize
const handleResize = () => {
  if (chartInstance) {
    chartInstance.resize()
  }
}

// Clean up
onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
  if (chartInstance) {
    chartInstance.dispose()
    chartInstance = null
  }
})
</script>

<style scoped>
.pie-chart-layout {
  text-align: center;
  background-color: white;
  width: 100%;
  min-height: 500px;
  border-radius: 8px;
  padding: 2rem;
  box-sizing: border-box;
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

.chart-content {
  width: 100%;
  height: 300px;
}
</style>