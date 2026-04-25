<script setup>
import { ref, onMounted, computed } from 'vue'
// Import layout components
import FullscreenLayout from './components/layouts/FullscreenLayout.vue'
import ListLayout from './components/layouts/ListLayout.vue'
import TwoColumnLayout from './components/layouts/TwoColumnLayout.vue'
import ContentLayout from './components/layouts/ContentLayout.vue'
import QALayout from './components/layouts/QALayout.vue'
import ThankYouLayout from './components/layouts/ThankYouLayout.vue'
// Import new chart layouts
import PieChartLayout from './components/layouts/PieChartLayout.vue'
import BarChartLayout from './components/layouts/BarChartLayout.vue'
import LineChartLayout from './components/layouts/LineChartLayout.vue'
import RadarChartLayout from './components/layouts/RadarChartLayout.vue'
import GaugeChartLayout from './components/layouts/GaugeChartLayout.vue'
import HeatMapChartLayout from './components/layouts/HeatMapChartLayout.vue'
// Import new content layouts
import SwimlaneLayout from './components/layouts/SwimlaneLayout.vue'
import QuadrantLayout from './components/layouts/QuadrantLayout.vue'
import _4QuadrantLayout from './components/layouts/4QuadrantLayout.vue'
import TwoColLayout from './components/layouts/TwoColLayout.vue'
import BeforeAfterLayout from './components/layouts/BeforeAfterLayout.vue'
import StepsLayout from './components/layouts/StepsLayout.vue'
import PhasesLayout from './components/layouts/PhasesLayout.vue'
import GridLayout from './components/layouts/GridLayout.vue'
import RowLayout from './components/layouts/RowLayout.vue'
import PracticeLayout from './components/layouts/PracticeLayout.vue'
import ExplainLayout from './components/layouts/ExplainLayout.vue'
import TableLayout from './components/layouts/TableLayout.vue'

const deck = ref(null)
const currentSlideIndex = ref(0)
const isLoading = ref(true)
const error = ref(null)
const isFullscreen = ref(false)
const zoomLevel = ref(100)
const jumpToSlideNumber = ref('')

const loadDeck = async () => {
  try {
    const response = await fetch('/deck.json')
    if (!response.ok) {
      throw new Error('Failed to load deck.json')
    }
    deck.value = await response.json()
    isLoading.value = false
  } catch (err) {
    error.value = err.message
    isLoading.value = false
  }
}

const nextSlide = () => {
  if (deck.value && currentSlideIndex.value < deck.value.slides.length - 1) {
    currentSlideIndex.value++
  }
}

const prevSlide = () => {
  if (currentSlideIndex.value > 0) {
    currentSlideIndex.value--
  }
}

const goToSlide = (index) => {
  currentSlideIndex.value = index
}

// Toggle fullscreen mode
const toggleFullscreen = () => {
  if (!document.fullscreenElement) {
    document.documentElement.requestFullscreen().catch(err => {
      console.error(`Error attempting to enable fullscreen: ${err.message}`)
    })
    isFullscreen.value = true
  } else {
    document.exitFullscreen()
    isFullscreen.value = false
  }
}

// Handle zoom level changes
const changeZoomLevel = (level) => {
  zoomLevel.value = level
}

// Handle jumping to a specific slide number
const handleJumpToSlide = () => {
  const slideNumber = parseInt(jumpToSlideNumber.value)
  if (!isNaN(slideNumber) && deck.value) {
    const targetIndex = slideNumber - 1
    if (targetIndex >= 0 && targetIndex < deck.value.slides.length) {
      currentSlideIndex.value = targetIndex
    }
  }
  jumpToSlideNumber.value = ''
}

// Map layout names to components
const layoutComponents = {
  fullscreen: FullscreenLayout,
  list: ListLayout,
  'two-column': TwoColumnLayout,
  content: ContentLayout,
  qa: QALayout,
  'thank-you': ThankYouLayout,
  // Chart layouts
  'pie-chart': PieChartLayout,
  'bar-chart': BarChartLayout,
  'line-chart': LineChartLayout,
  'radar-chart': RadarChartLayout,
  'gauge-chart': GaugeChartLayout,
  'heat-map-chart': HeatMapChartLayout,
  // Content layouts
  swimlane: SwimlaneLayout,
  quadrant: QuadrantLayout,
  '4quadrant': _4QuadrantLayout,
  'two-col': TwoColLayout,
  'before-after': BeforeAfterLayout,
  steps: StepsLayout,
  phases: PhasesLayout,
  grid: GridLayout,
  row: RowLayout,
  practice: PracticeLayout,
  explain: ExplainLayout,
  table: TableLayout
}

// Get current slide component based on layout
const currentSlideComponent = computed(() => {
  if (!deck.value || !deck.value.slides[currentSlideIndex.value]) {
    return ContentLayout
  }
  let layout = deck.value.slides[currentSlideIndex.value].layout
  if (!layout) return ContentLayout
  
  console.log(`Original layout: ${layout}`)
  
  // If layout already has hyphens, use it as-is
  if (layout.includes('-')) {
    return layoutComponents[layout] || ContentLayout
  }
  
  // Convert camelCase or PascalCase to kebab-case
  // Fixed regex to avoid leading hyphen
  layout = layout.replace(/(?<!^)([A-Z])/g, '-$1').toLowerCase()
  
  console.log(`After kebab-case: ${layout}`)
  
  // Special cases for layouts with numbers
  layout = layout.replace('4-quadrant-layout', '4quadrant')
  
  // Remove -layout suffix if present
  layout = layout.replace('-layout', '')
  
  console.log(`Final layout key: ${layout}`)
  
  return layoutComponents[layout] || ContentLayout
})

onMounted(() => {
  loadDeck()
})
</script>

<template>
  <div class="app">
    <header class="app-header">
      <h1>{{ deck?.title || 'PPT Presentation' }}</h1>
      <div class="header-controls">
        <!-- Fullscreen button -->
        <button class="control-button" @click="toggleFullscreen" title="Toggle Fullscreen">
          {{ isFullscreen ? 'Exit Fullscreen' : 'Fullscreen' }}
        </button>
        
        <!-- Zoom controls -->
        <div class="zoom-controls">
          <button class="control-button" @click="changeZoomLevel(Math.max(50, zoomLevel - 10))" title="Zoom Out">-</button>
          <span class="zoom-level">{{ zoomLevel }}%</span>
          <button class="control-button" @click="changeZoomLevel(Math.min(200, zoomLevel + 10))" title="Zoom In">+</button>
        </div>
        
        <!-- Slide number jump -->
        <div class="jump-controls">
          <input 
            type="number" 
            v-model="jumpToSlideNumber"
            @keyup.enter="handleJumpToSlide"
            placeholder="Slide number"
            min="1"
            :max="deck?.slides.length || 1"
            class="slide-input"
          >
          <button class="control-button" @click="handleJumpToSlide" title="Go to Slide">Go</button>
        </div>
        
        <!-- Current slide info -->
        <div class="slide-info">
          {{ currentSlideIndex + 1 }} / {{ deck?.slides.length || 0 }}
        </div>
      </div>
    </header>

    <main class="presentation-container">
      <div v-if="isLoading" class="loading">
        <p>Loading presentation...</p>
      </div>

      <div v-else-if="error" class="error">
        <p>Error: {{ error }}</p>
        <p>Please make sure deck.json exists in the project root.</p>
      </div>

      <div v-else-if="deck" class="presentation">
        <div class="slide-navigation">
          <button @click="prevSlide" :disabled="currentSlideIndex === 0">
            ← Previous
          </button>
          <button @click="nextSlide" :disabled="currentSlideIndex === deck.slides.length - 1">
            Next →
          </button>
        </div>

        <div class="slide-container" :style="{ zoom: zoomLevel / 100 }">
          <component
            v-if="deck.slides[currentSlideIndex]"
            :is="currentSlideComponent"
            :slide="deck.slides[currentSlideIndex]"
          />
        </div>



        <div class="slide-thumbnails">
          <div 
            v-for="(slide, index) in deck.slides" 
            :key="slide.id"
            class="thumbnail"
            :class="{ active: index === currentSlideIndex }"
            @click="goToSlide(index)"
          >
            <h4>{{ slide.title }}</h4>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  font-family: Arial, sans-serif;
  color: #333;
}

.app-header {
  background-color: rgba(255, 255, 255, 0.95);
  color: #333;
  padding: 0.75rem 1rem;
  text-align: center;
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 60px;
  box-sizing: border-box;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  border-radius: 8px;
  margin: 1rem;
  backdrop-filter: blur(10px);
}

.app-header h1 {
  margin: 0;
  font-size: 1.25rem;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 300px;
}

.header-controls {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.control-button {
  background-color: rgba(102, 126, 234, 0.1);
  color: #667eea;
  border: 1px solid rgba(102, 126, 234, 0.3);
  border-radius: 4px;
  padding: 0.4rem 0.8rem;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.3s;
  white-space: nowrap;
}

.control-button:hover {
  background-color: rgba(102, 126, 234, 0.2);
  border-color: rgba(102, 126, 234, 0.5);
}

.zoom-controls {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.zoom-level {
  font-size: 0.9rem;
  min-width: 45px;
}

.jump-controls {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.slide-input {
  width: 60px;
  padding: 0.4rem;
  border: none;
  border-radius: 4px;
  font-size: 0.9rem;
}

.slide-info {
  background-color: rgba(102, 126, 234, 0.1);
  color: #667eea;
  border: 1px solid rgba(102, 126, 234, 0.3);
  padding: 0.5rem 1rem;
  border-radius: 4px;
  font-size: 0.9rem;
  min-width: 80px;
  text-align: center;
}

.presentation-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

.loading, .error {
  text-align: center;
  padding: 4rem;
  font-size: 1.2rem;
}

.error {
  color: #e74c3c;
}

.presentation {
  display: grid;
  grid-template-columns: 1fr;
  grid-gap: 2rem;
}

.slide-navigation {
  grid-column: 1 / -1;
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 1rem;
}

.slide-navigation button {
  padding: 0.5rem 1rem;
  font-size: 1rem;
  background-color: #4a90e2;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.slide-navigation button:hover:not(:disabled) {
  background-color: #357abd;
}

.slide-navigation button:disabled {
  background-color: #cccccc;
  cursor: not-allowed;
}

.slide-container {
  border-radius: 12px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.15), 0 2px 8px rgba(0, 0, 0, 0.05);
  padding: 2.5rem;
  min-height: 550px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid rgba(255, 255, 255, 0.2);
  margin: 1rem;
}

.slide {
  max-width: 800px;
  text-align: center;
}

.slide-title {
  font-size: 2rem;
  margin-bottom: 2rem;
  color: #333;
}

.slide-content {
  text-align: left;
  font-size: 1.2rem;
  line-height: 1.6;
}

.slide-content ul {
  list-style-position: inside;
}

.slide-content li {
  margin-bottom: 0.5rem;
}



.slide-thumbnails {
  grid-column: 1 / -1;
  display: flex;
  gap: 1rem;
  overflow-x: auto;
  padding: 1rem 0;
}

.thumbnail {
  background-color: white;
  border-radius: 4px;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
  padding: 1rem;
  min-width: 200px;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.thumbnail:hover {
  transform: translateY(-5px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
}

.thumbnail.active {
  border: 2px solid #4a90e2;
}

.thumbnail h4 {
  margin: 0;
  font-size: 0.9rem;
  color: #333;
}



@media (max-width: 768px) {

  
  .app-header {
    flex-direction: column;
    gap: 1rem;
  }
  
  .slide.layout-two-column {
    grid-template-columns: 1fr;
  }
  
  .slide.layout-fullscreen .slide-title,
  .slide.layout-qa .slide-title,
  .slide.layout-thank-you .slide-title {
    font-size: 2rem;
  }
}
</style>
