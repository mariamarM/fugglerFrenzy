<script setup>

import { ref } from "vue"

import Board from "./components/Board.vue"
import Bench from "./components/Bench.vue"
import Shop from "./components/Shop.vue"

const boardUnits = ref([])
const benchUnits = ref([])

function buy(unit){

benchUnits.value.push({
  ...unit,
  id: Date.now()
})

}

function place({item,position}){

benchUnits.value = benchUnits.value.filter(
  u => u.id !== item.id
)
const exists = boardUnits.value.find(
u => u.x === position.x && u.y === position.y
)

if(exists) return

boardUnits.value.push({
  ...item,
  x:position.x,
  y:position.y
})

}

</script>

<template>

<h1>FugglerFrenzzy</h1>

<Board
:units="boardUnits"
@place="place"
/>

<Bench
:units="benchUnits"
/>

<Shop
@buy="buy"
/>

</template>