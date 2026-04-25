<template>
  <div class="fullscreen-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div v-if="slide.subtitle" class="slide-subtitle">{{ slide.subtitle }}</div>
    <div class="slide-content">
      <div v-if="slide.content?.additionalInfo" class="additional-info">
        {{ slide.content.additionalInfo }}
      </div>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  slide: {
    type: Object,
    required: true
  }
})
</script>

<style scoped>
.fullscreen-layout {
  min-height: 600px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 2rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 12px;
  position: relative;
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
}

.slide-title {
  font-size: 3.5rem;
  margin-bottom: 1.5rem;
  font-weight: 700;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
}

.slide-subtitle {
  font-size: 1.5rem;
  margin-bottom: 2rem;
  opacity: 0.9;
  font-weight: 300;
}

.additional-info {
  white-space: pre-line;
  font-size: 1.1rem;
  opacity: 0.95;
  line-height: 1.6;
  font-weight: 400;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  padding: 2rem;
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  max-width: 800px;
  margin-top: 1rem;
}
</style>