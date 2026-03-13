<script setup>
import { ref } from 'vue'

const gridSize = 8
const gridCells = ref([])

for (let y = 1; y <= gridSize; y++) {
  for (let x = 1; x <= gridSize; x++) {
    gridCells.value.push({ x, y })
  }
}
</script>

<template>
  <div style="background: rgba(255, 255, 255, 0.1); padding: 20px; margin: 20px 0; border-radius: 10px; backdrop-filter: blur(10px);">
    <h3>Battle Board</h3>
    <div 
      style="display: grid; grid-template-columns: repeat(8, 1fr); gap: 1px; width: 100%; max-width: 400px; aspect-ratio: 1; margin: 0 auto; background: #333;"
    >
      <div
        v-for="cell in gridCells"
        :key="`${cell.x}-${cell.y}`"
        style="width: 100%; height: 100%;"
        :style="{ 
          backgroundColor: (cell.x + cell.y) % 2 === 0 ? '#f0d9b5' : '#b58863',
          borderTop: cell.y === 1 ? '3px solid #3498db' : 'none',
          borderBottom: cell.y === 4 ? '3px solid #3498db' : 'none',
          borderTop: cell.y === 5 ? '3px solid #e74c3c' : 'none',
          borderBottom: cell.y === 8 ? '3px solid #e74c3c' : 'none'
        }"
      >
        {{ cell.x }},{{ cell.y }}
      </div>
    </div>
    <div style="display: flex; justify-content: space-between; margin-top: 10px; font-size: 12px; color: white; opacity: 0.8;">
      <div>Your Zone (Top 4 rows)</div>
      <div>Opponent's Zone (Bottom 4 rows)</div>
    </div>
  </div>
</template>
