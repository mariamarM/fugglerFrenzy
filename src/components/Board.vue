<script setup>
const props = defineProps({
  units: {
    type: Array,
    default: () => []
  }
})

const emit = defineEmits(["place"])

const size = 12

function dragOver(e) {
  e.preventDefault()
}

function isPlayerZone(y) {
  return y > size / 2
}

function isEnemyZone(y) {
  return y <= size / 2
}

function drop(e, x, y) {
  e.preventDefault()

  if (isEnemyZone(y)) return

  const data = e.dataTransfer.getData("unit")
  if (!data) return

  const item = JSON.parse(data)
  
  emit("place", {
    item: {
      ...item,
      x,
      y
    },
    position: { x, y }
  })
}

function unitAt(x, y) {
  return props.units.find(u => u.x === x && u.y === y)
}
</script>

<template>
  <div class="board">
    <div
      v-for="y in size"
      :key="'row' + y"
      class="row"
    >
      <div
        v-for="x in size"
        :key="x + '-' + y"
        class="cell"
        :class="{
          playerZone: isPlayerZone(y),
          enemyZone: isEnemyZone(y)
        }"
        @dragover="dragOver"
        @drop="drop($event, x, y)"
      >
        <div
          v-if="unitAt(x, y)"
          class="unit-on-board"
        >
          <img 
            :src="unitAt(x, y).image" 
            :alt="unitAt(x, y).name"
            class="unit-image"
            @error="(e) => e.target.src = 'https://via.placeholder.com/40?text=?'"
          >
       
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.playerZone {
  background: #1e3a1e;
}

.enemyZone {
  background: #3a1e1e;
  opacity: 0.6;
}

.board {
  width: 600px;
  height: 600px;
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  background: #222;
  border: 4px solid white;
  margin: auto;
}

.row {
  display: contents;
}

.cell {
  border: 1px solid #444;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.unit-on-board {
  width: 90%;
  height: 90%;
  background: cyan;
  border-radius: 4px;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border: 1px solid gold;
}

.unit-image {
  width: 100%;
  height: 70%;
  object-fit: cover;
  background: #444;
}

.unit-stats {
  background: rgba(0,0,0,0.7);
  color: white;
  font-size: 10px;
  text-align: center;
  padding: 2px;
}

.health {
  color: #ff6b6b;
}
</style>