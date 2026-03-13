<script setup>
const emit = defineEmits(["buy"])

const units = [
  {
    id: 1,
    name: "Knight",
    damage: 10,
    health: 40,
    cost: 3,
    type: "guerrero",
    typeColor: "#d32f2f", 
    image: "/units/knight.png",
    ability: "Golpe poderoso"
  },
  {
    id: 2,
    name: "Archer",
    damage: 15,
    health: 25,
    cost: 2,
    type: "arquero",
    typeColor: "#1976d2", 
    image: "/units/julio.png",
    ability: "Disparo preciso"
  },
  {
    id: 3,
    name: "Mage",
    damage: 20,
    health: 20,
    cost: 4,
    type: "mago",
    typeColor: "#7b1fa2", 
    image: "/units/lacobra.png",
    ability: "Bola de fuego"
  }
]
</script>

<template>
  <div class="shop-container">
    <h2 class="shop-title">🛒 TIENDA DE UNIDADES</h2>
    <div class="cards-grid">
      <div
        v-for="unit in units"
        :key="unit.id"
        class="unit-card"
        @click="emit('buy', unit)"
      >
       
        <div class="card-type" :style="{ backgroundColor: unit.typeColor }">
          {{ unit.type.toUpperCase() }}
        </div>

        
        <div class="card-content">
          
          <div class="character-image">
            <img :src="unit.image" :alt="unit.name" @error="(e) => e.target.src = 'https://via.placeholder.com/80?text=?'">
          </div>

         
          <div class="character-stats">
            

         
            <div class="stats-row">
              <div class="stat cost">
                <span class="stat-icon">💰</span>
                <span class="stat-value">{{ unit.cost }}</span>
              </div>
              
              <div class="stat damage">
                <span class="stat-icon">⚔️</span>
                <span class="stat-value">{{ unit.damage }}</span>
              </div>
              
              <div class="stat health">
                <span class="stat-icon">❤️</span>
                <span class="stat-value">{{ unit.health }}</span>
              </div>
            </div>

           
           
          </div>
        </div>

        <div class="card-footer">
          <button class="buy-button" @click.stop="emit('buy', unit)">
            COMPRAR (💰 {{ unit.cost }})
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.shop-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Arial', sans-serif;
}

.shop-title {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
  font-size: 28px;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
}

.cards-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  justify-content: center;
}

.unit-card {
  width: 350px;
  background: linear-gradient(145deg, #ffffff, #f0f0f0);
  border-radius: 15px;
  box-shadow: 0 10px 20px rgba(0,0,0,0.2);
  overflow: hidden;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
  border: 2px solid #ddd;
}

.unit-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 30px rgba(0,0,0,0.3);
  border-color: #999;
}

.card-type {
  padding: 5px 10px;
  color: white;
  font-weight: bold;
  font-size: 12px;
  text-align: center;
  letter-spacing: 1px;
  text-shadow: 1px 1px 2px rgba(0,0,0,0.3);
}

.card-content {
  display: flex;
  padding: 15px;
  gap: 15px;
}

.character-image {
  width: 100px;
  height: 100px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  border: 3px solid #fff;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
}

.character-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.character-stats {
  flex: 1;
  display: flex;
  flex-direction: column;
  flex-wrap: wrap;
  gap: 8px;
}

.character-name {
  margin: 0;
  font-size: 20px;
  font-weight: bold;
  color: #333;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.character-ability {
  background: #f5f5f5;
  padding: 4px 8px;
  border-radius: 20px;
  font-size: 13px;
  display: flex;
  align-items: center;
  gap: 5px;
  border: 1px solid #e0e0e0;
}

.ability-label {
  font-size: 14px;
}

.ability-text {
  color: #555;
  font-style: italic;
}

.stats-row {
  display: flex;
  gap: 12px;
  margin-top: 5px;
}

.stat {
  flex: 1;
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 4px 8px;
  border-radius: 20px;
  font-weight: bold;
  font-size: 14px;
}

.stat.cost {
  background: #fff3e0;
  color: #f57c00;
}

.stat.damage {
  background: #ffebee;
  color: #c62828;
}

.stat.health {
  background: #e8f5e9;
  color: #2e7d32;
}

.stat-icon {
  font-size: 14px;
}

.stat-value {
  font-weight: bold;
}

.stat-bars {
  margin-top: 8px;
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.bar-container {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 11px;
}

.bar-label {
  width: 35px;
  color: #666;
}

.bar-bg {
  flex: 1;
  height: 8px;
  background: #e0e0e0;
  border-radius: 10px;
  overflow: hidden;
}

.bar-fill {
  height: 100%;
  border-radius: 10px;
  transition: width 0.3s;
}

.damage-bar {
  background: linear-gradient(90deg, #f44336, #ff9800);
}

.health-bar {
  background: linear-gradient(90deg, #4caf50, #8bc34a);
}

.card-footer {
  padding: 12px 15px;
  background: rgba(0,0,0,0.03);
  border-top: 1px solid #e0e0e0;
}

.buy-button {
  width: 100%;
  padding: 10px;
  background: linear-gradient(145deg, #4CAF50, #45a049);
  color: white;
  border: none;
  border-radius: 8px;
  font-weight: bold;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.2s;
  text-transform: uppercase;
  letter-spacing: 1px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.2);
}

.buy-button:hover {
  background: linear-gradient(145deg, #45a049, #3d8b40);
  transform: scale(1.02);
  box-shadow: 0 4px 8px rgba(0,0,0,0.3);
}

.buy-button:active {
  transform: scale(0.98);
}
</style>