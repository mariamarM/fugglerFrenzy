<script setup>

import { onMounted } from "vue"
import * as THREE from "three"

let scene, camera, renderer

onMounted(()=>{

console.log("THREE GAME STARTED")

// escena
scene = new THREE.Scene()
scene.background = new THREE.Color(0x0a3d0a)

// cámara
camera = new THREE.PerspectiveCamera(
75,
window.innerWidth/window.innerHeight,
0.1,
1000
)

camera.position.set(0,15,20)
camera.lookAt(0,0,0)

// renderer
renderer = new THREE.WebGLRenderer({antialias:true})
renderer.setSize(window.innerWidth,window.innerHeight)

document.getElementById("three-container").appendChild(renderer.domElement)


// luz
const light = new THREE.DirectionalLight(0xffffff,1)
light.position.set(10,20,10)
scene.add(light)


// tablero
const boardGeo = new THREE.PlaneGeometry(20,20,20,20)

const boardMat = new THREE.MeshBasicMaterial({
color:0x2ecc71,
wireframe:true
})

const board = new THREE.Mesh(boardGeo,boardMat)
board.rotation.x = -Math.PI/2

scene.add(board)


// cubos

function createCube(x,z){

const geo = new THREE.BoxGeometry(1,1,1)

const mat = new THREE.MeshNormalMaterial()

const cube = new THREE.Mesh(geo,mat)

cube.position.set(x,0.5,z)

scene.add(cube)

}

createCube(-4,0)
createCube(0,0)
createCube(4,0)


// render loop

function animate(){

requestAnimationFrame(animate)

renderer.render(scene,camera)

}

animate()

})

</script>

<template>

<div id="ui">

<h1>Autochess Prototype</h1>

<div id="three-container"></div>

</div>

</template>

<style>

body{
margin:0;
}

#ui{

width:100vw;
height:100vh;

display:flex;
flex-direction:column;
align-items:center;

background:#111;
color:white;

}

#three-container{

width:90vw;
height:80vh;

border:3px solid white;

}

canvas{

width:100% !important;
height:100% !important;

}

</style>