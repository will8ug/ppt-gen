<template>
  <div class="before-after-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="before-after-container">
      <!-- Before Section -->
      <div class="section before">
        <div class="section-header">
          <div class="section-icon before-icon">
            <span>Before</span>
          </div>
          <h3 class="section-title">{{ processedData.beforeTitle }}</h3>
        </div>
        <div class="section-content">
          <ul v-if="processedData.beforeItems.length > 0" class="content-list">
            <li v-for="(item, index) in processedData.beforeItems" :key="index">{{ item }}</li>
          </ul>
          <div v-else class="content-placeholder">
            <p>Before implementation</p>
          </div>
        </div>
      </div>
      
      <!-- Separator -->
      <div class="separator">
        <div class="separator-icon">→</div>
      </div>
      
      <!-- After Section -->
      <div class="section after">
        <div class="section-header">
          <div class="section-icon after-icon">
            <span>After</span>
          </div>
          <h3 class="section-title">{{ processedData.afterTitle }}</h3>
        </div>
        <div class="section-content">
          <ul v-if="processedData.afterItems.length > 0" class="content-list">
            <li v-for="(item, index) in processedData.afterItems" :key="index">{{ item }}</li>
          </ul>
          <div v-else class="content-placeholder">
            <p>After implementation</p>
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

// Process data to support both object format (with before/after/comparison) and array format
const processedData = computed(() => {
  const content = props.slide?.content || {};
  const result = {
    beforeTitle: 'Before',
    afterTitle: 'After',
    beforeItems: [],
    afterItems: []
  };
  
  if (typeof content === 'object' && content !== null) {
    // Object format with before, after, and comparison
    if (content.before) {
      result.beforeTitle = content.before;
    }
    if (content.after) {
      result.afterTitle = content.after;
    }
    
    // Handle comparison array ("problem → solution" format)
    if (Array.isArray(content.comparison)) {
      content.comparison.forEach(item => {
        if (typeof item === 'string') {
          const parts = item.split('→').map(s => s.trim());
          if (parts.length >= 2) {
            result.beforeItems.push(parts[0]);
            result.afterItems.push(parts[1]);
          }
        }
      });
    }
    
    // Handle direct before/after content arrays
    if (Array.isArray(content.beforeContent)) {
      result.beforeItems = content.beforeContent;
    }
    if (Array.isArray(content.afterContent)) {
      result.afterItems = content.afterContent;
    }
  } else if (Array.isArray(content)) {
    // Legacy array format
    let currentSection = null;
    
    content.forEach(line => {
      if (typeof line === 'string') {
        const lowerLine = line.toLowerCase();
        if (lowerLine.startsWith('before:')) {
          currentSection = 'before';
          result.beforeTitle = line.substring(7).trim() || 'Before';
        } else if (lowerLine.startsWith('after:')) {
          currentSection = 'after';
          result.afterTitle = line.substring(5).trim() || 'After';
        } else if (currentSection && line.trim()) {
          if (currentSection === 'before') {
            result.beforeItems.push(line.trim());
          } else {
            result.afterItems.push(line.trim());
          }
        }
      }
    });
  }
  
  return result;
})
</script>

<style scoped>
.before-after-layout {
  text-align: center;
  background-color: white;
  width: 100%;
  min-height: 500px;
  border-radius: 8px;
  padding: 2rem;
  box-sizing: border-box;
}

.before-after-layout .slide-title {
  margin-bottom: 2rem;
}

.before-after-container {
  display: flex;
  align-items: stretch;
  gap: 2rem;
  padding: 0 2rem;
}

.section {
  flex: 1;
  background-color: white;
  border: 2px solid #e9ecef;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.section.before {
  border-color: #d0021b;
}

.section.after {
  border-color: #50e3c2;
}

.section-header {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 1rem;
  background-color: #f8f9fa;
  border-bottom: 1px solid #e9ecef;
}

.section-icon {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-weight: bold;
  font-size: 0.9rem;
}

.before-icon {
  background-color: #d0021b;
}

.after-icon {
  background-color: #50e3c2;
}

.section-title {
  margin: 0;
  font-size: 1.2rem;
  color: #333;
}

.section-content {
  flex: 1;
  padding: 1.5rem;
  text-align: left;
}

.content-list {
  list-style-type: disc;
  list-style-position: inside;
  line-height: 1.6;
  color: #666;
  padding: 0;
  margin: 0;
}

.content-list li {
  margin-bottom: 0.5rem;
}

.content-placeholder {
  color: #999;
  font-style: italic;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.separator {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem;
}

.separator-icon {
  font-size: 2rem;
  color: #4a90e2;
  font-weight: bold;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.2); }
}

@media (max-width: 768px) {
  .before-after-container {
    flex-direction: column;
  }
}
</style>