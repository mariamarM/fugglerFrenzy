<script setup>
const props = defineProps({
  units: Array
})

function dragStart(unit, e) {
  e.dataTransfer.setData(
    "unit",
    JSON.stringify(unit)
  )
}
</script>

<template>
  <div class="bench">
    <div
      v-for="unit in units"
      class="bench-unit"
      draggable="true"
      @dragstart="dragStart(unit, $event)"
      :key="unit.id"
    >
      <img 
        :src="unit.image" 
        :alt="unit.name"
        class="unit-image"
        @error="(e) => e.target.src = 'https://via.placeholder.com/50?text=?'"
      >
    </div>
  </div>
</template>

<style scoped>
.bench {
  display: flex;
  gap: 10px;
  width: 600px;
  margin: 20px auto;
  padding: 10px;
  background: #333;
  border: 3px solid white;
}

.bench-unit {
  width: 50px;
  height: 50px;
  cursor: grab;
  position: relative;
  overflow: hidden; 
  border-radius: 4px; 
}

.unit-image {
  width: 100%; 
  height: 100%; 
  object-fit: cover; 
 display: block; 
}
</style>