<script setup>
import {computed, ref} from 'vue'

const activePlayerIndex = ref(0);
const isGameRunning = ref(false);
const isRolling = ref(false);
const currentDiceValue = ref(1);

// computed property ty dynamically fetch dice asset
const diceImageSource = computed(() => {
  return `/resources/images/dice-${currentDiceValue.value}.png`

});

const players = ref(
    [
      {
        name: 'Mike J',
        currentScore: 0,
        totalScore: 0
      },
      {
        name: 'Sara W.H.',
        currentScore: 0,
        totalScore: 0
      }
    ]
);

function setInitialParams() {
  activePlayerIndex.value = 0;
  isGameRunning.value = false;
  players.value.forEach((player) => {
    player.currentScore = 0;
    player.totalScore = 0;
    isGameRunning.value = false;
  })
}

function startGame() {
  isGameRunning.value = true;
}

function rollDice() {
  // Prevent button spamming while the animation is playing
  if (isRolling.value) return
  isRolling.value = true

  // 1. Determine the single true final outcome immediately
  const finalRolledValue = Math.floor(Math.random() * 6) + 1;

  // 2. Rapidly shuffle the dice faces every 70ms to create the illusion of rolling
  const faceShuffleTimer = setInterval(() => {
    currentDiceValue.value = Math.floor(Math.random() * 6) + 1
  }, 70)

  // 3. Pause for 1.5 seconds for the animation before updating the game scores
  setTimeout(() => {
    clearInterval(faceShuffleTimer) // Stop the visual shuffling

    currentDiceValue.value = finalRolledValue // Lock onto the final true value
    isRolling.value = false // Stop the CSS animation

    // 4. Run your game logic using the final rolled value
    const currentPlayer = players.value[activePlayerIndex.value];

    if (finalRolledValue === 1) {
      console.log('Sorry, the 1 was rolled. Switching to another player');
      currentPlayer.currentScore = 0;
      activePlayerIndex.value = activePlayerIndex.value === 0 ? 1 : 0;
    } else {
      currentPlayer.currentScore += finalRolledValue;
    }
  }, 1500)
}

function handleHold() {
  if (isRolling.value) return
  const currentPlayer = players.value[activePlayerIndex.value];
  currentPlayer.totalScore += currentPlayer.currentScore;
  if (currentPlayer.totalScore >= 100) {
    console.log(`${currentPlayer.name} win! Congrats!`);
    setInitialParams();
  } else {
    currentPlayer.currentScore = 0;
    activePlayerIndex.value = activePlayerIndex.value === 0 ? 1 : 0;
  }
}

</script>

<template>
  <div class="container">
    <div class="game-field">
      <div class="player-section-1" :class = "{'player--inactive': activePlayerIndex !== 0 && isGameRunning}">
        <h2>{{ players[0].name }}</h2>
        <p class="total-score">{{ players[0].totalScore }}</p>
        <div class="current-score">
          <h3>Current</h3>
          <p class="current-score-value">{{ players[0].currentScore }}</p>
        </div>
      </div>
      <div class="player-section-2" :class = "{'player--inactive': activePlayerIndex !== 1 && isGameRunning}">
        <h2>{{ players[1].name }}</h2>
        <p class="total-score">{{ players[1].totalScore }}</p>
        <div class="current-score">
          <h3>Current</h3>
          <p class="current-score-value">{{ players[1].currentScore }}</p>
        </div>
      </div>
      <button class="new-game" @click="startGame" :disabled="isGameRunning">🔄️ new game</button>
      <img class="dice-img" :src="diceImageSource" :class="{ 'dice--rolling': isRolling }" alt="">
      <button class="roll-dice"  :disabled="!isGameRunning" @click="rollDice">🎲 roll dice</button>
      <button class="hold" :disabled="!isGameRunning" @click="handleHold">🛑 hold</button>
    </div>
  </div>
</template>

<style scoped>

.player--inactive {
  opacity: 0.3;
}

button {
  position: absolute;
  width: 160px;
  height: 40px;
  left: calc(50% - 80px);
  border: none;
  border-radius: 100px;
  background-color: rgba(255, 255, 255, 0.4);
  text-transform: uppercase;
  padding-top: 3px;
  font-size: 1rem;
  cursor: pointer;
}

button:hover {
  background-color: white;
}

.new-game {
  top: 5%;
}

.roll-dice {
  top: 65%;
}

.hold {
  top: 80%;
}

.container {
  display: flex;
  align-items: center;
  justify-content: center;
  max-width: 1200px;
  padding: 0 20px;
  margin: 0 auto;
  width: 100%;
  height: 100vh;
  background-color: #454040;
}

.game-field {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 70%;
  height: 500px;
  min-width: 800px;
  font-family: Roboto, sans-serif;
}


.player-section-1, .player-section-2, .current-score {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

.player-section-1 {
  background-color: #D4A5B2;
  width: 50%;
  height: 100%;
  border-top-left-radius: 15px;
  border-bottom-left-radius: 15px;
}

.player-section-2 {
  background-color: #B16F8B;
  width: 50%;
  height: 100%;
  border-top-right-radius: 15px;
  border-bottom-right-radius: 15px;
}

.current-score {
  margin-top: 25%;
  background-color: #B93D60;
  padding: 20px 50px;
  color: white;
  border-radius: 10px;
}

.total-score {
  color: #B93D60;
  font-size: 4.5rem;
}

h2 {
  font-size: 2.5rem;
  font-weight: 300;
  text-transform: uppercase;
  color: #212121;
}

h3 {
  text-transform: uppercase;
  font-weight: 300;
}

.current-score-value {
  font-size: 2rem;
}

.dice-img {
  position: absolute;
  width: 160px;
  height: auto;
  left: calc(50% - 80px);
  top: 25%;
  transition: filter 0.1s ease;
}

/* Triggers when isRolling is true */
.dice--rolling {
  animation: spinAndBlur 1.5s infinite linear;
}

@keyframes spinAndBlur {
  0% {
    transform: rotate(0deg) scale(1);
    filter: blur(0px);
  }
  50% {
    transform: rotate(360deg) scale(1.6);
    filter: blur(3px); /* Gives a smooth optical illusion of high speed */
  }
  100% {
    transform: rotate(720deg) scale(1);
    filter: blur(0px);
  }
}
</style>
