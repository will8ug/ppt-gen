<template>
  <div class="table-layout">
    <h2 class="slide-title">{{ slide.title }}</h2>
    <div class="table-container">
      <table class="content-table">
        <!-- Table header -->
        <thead>
          <tr>
            <th v-for="(header, index) in headers" :key="index">
              {{ header }}
            </th>
          </tr>
        </thead>
        <!-- Table body -->
        <tbody>
          <tr v-for="(row, rowIndex) in tableRows" :key="rowIndex">
            <td v-for="(cell, cellIndex) in row" :key="cellIndex">
              {{ cell }}
            </td>
          </tr>
        </tbody>
      </table>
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

const headers = computed(() => {
  const content = props.slide?.content || {};
  
  // Support both object format (with headers key) and array format
  if (typeof content === 'object' && content !== null) {
    // If content has headers property (object format)
    if (content.headers && Array.isArray(content.headers)) {
      return content.headers;
    }
    // If content is an array (legacy format)
    if (Array.isArray(content) && content.length > 0) {
      // First line contains headers separated by |
      const firstLine = content[0];
      if (firstLine) {
        return firstLine.split('|').map(header => header.trim());
      }
    }
  }
  
  // Fallback headers
  return ['Column 1', 'Column 2', 'Column 3'];
})

const tableRows = computed(() => {
  const content = props.slide?.content || {};
  
  // Support both object format (with rows key) and array format
  if (typeof content === 'object' && content !== null) {
    // If content has rows property (object format)
    if (content.rows && Array.isArray(content.rows)) {
      return content.rows;
    }
    // If content is an array (legacy format)
    if (Array.isArray(content) && content.length > 1) {
      // Content lines after first contain row data separated by |
      return content.slice(1).map(line => {
        return line.split('|').map(cell => cell.trim());
      });
    }
  }
  
  // Fallback rows
  return [
    ['Row 1, Cell 1', 'Row 1, Cell 2', 'Row 1, Cell 3'],
    ['Row 2, Cell 1', 'Row 2, Cell 2', 'Row 2, Cell 3'],
    ['Row 3, Cell 1', 'Row 3, Cell 2', 'Row 3, Cell 3'],
    ['Row 4, Cell 1', 'Row 4, Cell 2', 'Row 4, Cell 3']
  ];
})
</script>

<style scoped>
.table-layout {
  text-align: center;
  background-color: white;
  width: 100%;
  min-height: 500px;
  border-radius: 8px;
  padding: 2rem;
  box-sizing: border-box;
}

.table-layout .slide-title {
  margin-bottom: 2rem;
}

.table-container {
  padding: 0 1rem;
  overflow-x: auto;
}

.content-table {
  width: 100%;
  max-width: 1000px;
  margin: 0 auto;
  border-collapse: collapse;
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  overflow: hidden;
}

.content-table thead {
  background-color: #4a90e2;
  color: white;
}

.content-table th {
  padding: 1rem;
  text-align: left;
  font-weight: bold;
  font-size: 1rem;
  border-bottom: 2px solid #357abd;
}

.content-table tbody tr {
  border-bottom: 1px solid #e9ecef;
  transition: background-color 0.2s ease;
}

.content-table tbody tr:hover {
  background-color: #f8f9fa;
}

.content-table tbody tr:last-child {
  border-bottom: none;
}

.content-table td {
  padding: 1rem;
  text-align: left;
  color: #666;
  line-height: 1.5;
}

/* Add zebra striping */
.content-table tbody tr:nth-child(even) {
  background-color: #f8f9fa;
}

.content-table tbody tr:nth-child(even):hover {
  background-color: #e9ecef;
}
</style>