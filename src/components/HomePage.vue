<template>
  <div class="game">
    <h1>Tic Tac Toe</h1>
    
    <!-- Sélection du mode de jeu -->
    <div class="mode-selector" v-if="!gameStarted">
      <h2>Choisissez un mode de jeu</h2>
      <button @click="startGame('pvp')" class="mode-btn">
        👥 Joueur vs Joueur
      </button>
      <button @click="startGame('pvc')" class="mode-btn">
        🤖 Joueur vs Ordinateur
      </button>
    </div>

    <!-- Jeu -->
    <div v-else>
      <div class="game-info">
        <p class="mode-display">
          Mode: {{ gameMode === 'pvp' ? '👥 Joueur vs Joueur' : '🤖 vs Ordinateur' }}
        </p>
        <div class="status">
          <p v-if="winner" class="winner-message">
            🎉 {{ winner === 'X' ? 'Vous avez' : (gameMode === 'pvc' ? 'L\'ordinateur a' : 'O a') }} gagné !
          </p>
          <p v-else-if="isDraw">Match nul ! 🤝</p>
          <p v-else>
            Joueur actuel : {{ currentPlayer }}
            <span v-if="gameMode === 'pvc' && currentPlayer === 'O'"> (Ordinateur réfléchit...)</span>
          </p>
        </div>
      </div>

      <div class="board">
        <div
          v-for="(cell, index) in board"
          :key="index"
          class="cell"
          :class="{ 
            'cell-x': cell === 'X', 
            'cell-o': cell === 'O',
            'disabled': isComputerTurn
          }"
          @click="makeMove(index)"
        >
          {{ cell }}
        </div>
      </div>

      <div class="buttons">
        <button class="reset-btn" @click="resetGame">Nouvelle partie</button>
        <button class="menu-btn" @click="backToMenu">Retour au menu</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue';

const board = ref(Array(9).fill(null));
const currentPlayer = ref('X');
const winner = ref(null);
const gameMode = ref(null); 
const gameStarted = ref(false);
const isComputerTurn = ref(false);

const winningCombinations = [
  [0, 1, 2], [3, 4, 5], [6, 7, 8], // lignes
  [0, 3, 6], [1, 4, 7], [2, 5, 8], // colonnes
  [0, 4, 8], [2, 4, 6]             // diagonales
];

const isDraw = computed(() => {
  return !winner.value && board.value.every(cell => cell !== null);
});

const checkWinner = () => {
  for (const combination of winningCombinations) {
    const [a, b, c] = combination;
    if (board.value[a] && 
        board.value[a] === board.value[b] && 
        board.value[a] === board.value[c]) {
      return board.value[a];
    }
  }
  return null;
};

const getEmptyCells = () => {
  return board.value.map((cell, index) => cell === null ? index : null).filter(val => val !== null);
};

const computerMove = () => {
  isComputerTurn.value = true;
  
  setTimeout(() => {
    const emptyCells = getEmptyCells();
    
    if (emptyCells.length === 0 || winner.value) {
      isComputerTurn.value = false;
      return;
    }

    let move = findBestMove();
    
    if (move === null) {
      move = emptyCells[Math.floor(Math.random() * emptyCells.length)];
    }

    board.value[move] = 'O';
    winner.value = checkWinner();
    
    if (!winner.value) {
      currentPlayer.value = 'X';
    }
    
    isComputerTurn.value = false;
  }, 500); 
};

const findBestMove = () => {
  for (const cell of getEmptyCells()) {
    board.value[cell] = 'O';
    if (checkWinner() === 'O') {
      board.value[cell] = null;
      return cell;
    }
    board.value[cell] = null;
  }

  for (const cell of getEmptyCells()) {
    board.value[cell] = 'X';
    if (checkWinner() === 'X') {
      board.value[cell] = null;
      return cell;
    }
    board.value[cell] = null;
  }

  if (board.value[4] === null) {
    return 4;
  }

  const corners = [0, 2, 6, 8];
  const availableCorners = corners.filter(corner => board.value[corner] === null);
  if (availableCorners.length > 0) {
    return availableCorners[Math.floor(Math.random() * availableCorners.length)];
  }

  return null;
};

const makeMove = (index) => {
  if (board.value[index] || winner.value || isComputerTurn.value) return;
  
  board.value[index] = currentPlayer.value;
  winner.value = checkWinner();
  
  if (!winner.value && !isDraw.value) {
    currentPlayer.value = currentPlayer.value === 'X' ? 'O' : 'X';
  }
};

const startGame = (mode) => {
  gameMode.value = mode;
  gameStarted.value = true;
};

const resetGame = () => {
  board.value = Array(9).fill(null);
  currentPlayer.value = 'X';
  winner.value = null;
  isComputerTurn.value = false;
};

const backToMenu = () => {
  resetGame();
  gameStarted.value = false;
  gameMode.value = null;
};

watch(currentPlayer, (newPlayer) => {
  if (newPlayer === 'O' && gameMode.value === 'pvc' && !winner.value && !isDraw.value) {
    computerMove();
  }
});
</script>