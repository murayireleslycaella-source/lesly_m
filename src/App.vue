<template>
  <div class="game-wrapper">
    <div class="scanlines"></div>

    <!-- Start Screen -->
    <div v-if="!gameStarted && !isGameOver" class="start-screen">
      <div class="logo-area">
        <div class="pixel-logo">PIXEL</div>
        <div class="pixel-logo accent">SURVIVOR</div>
        <div class="studio-tag">by PixelForge Studio</div>
      </div>
      <div class="start-instructions">
        <p>🎮 MOVE: Arrow Keys or WASD</p>
        <p>⚡ Dodge the falling hazards</p>
        <p>❤️ Survive as long as you can!</p>
        <p class="difficulty-label">DIFFICULTY</p>
        <div class="difficulty-buttons">
          <button
            v-for="d in difficulties"
            :key="d.id"
            :class="['diff-btn', { active: selectedDifficulty === d.id }]"
            @click="selectedDifficulty = d.id"
          >{{ d.label }}</button>
        </div>
      </div>
      <button class="start-btn" @click="startGame">▶ START GAME</button>
      <div v-if="highScore > 0" class="high-score-display">
        🏆 HIGH SCORE: {{ highScore }}
      </div>
    </div>

    <!-- Game Active -->
    <template v-if="gameStarted && !isGameOver">
      <GameHUD
        :score="score"
        :health="health"
        :timer="timer"
        :high-score="highScore"
      />
      <GameBoard
        :hazards="hazards"
        :player="player"
        :board-width="boardWidth"
        :board-height="boardHeight"
      />
    </template>

    <!-- Game Over Overlay -->
    <GameOver
      v-if="isGameOver"
      :score="score"
      :high-score="highScore"
      :timer="timer"
      @restart="restartGame"
      @menu="goToMenu"
    />
  </div>
</template>

<script>
import { ref, reactive, computed, watch, onUnmounted, onMounted } from 'vue'
import GameHUD from './components/GameHUD.vue'
import GameBoard from './components/GameBoard.vue'
import GameOver from './components/GameOver.vue'

export default {
  name: 'App',
  components: { GameHUD, GameBoard, GameOver },

  setup() {
    // ── Constants ──────────────────────────────────────────────
    const boardWidth = 600
    const boardHeight = 480
    const PLAYER_SIZE = 32
    const PLAYER_SPEED = 6

    const difficulties = [
      { id: 'easy',   label: '😊 Easy',   spawnBase: 1800, speedBase: 2.0, healthDrain: 18 },
      { id: 'normal', label: '😤 Normal', spawnBase: 1200, speedBase: 3.0, healthDrain: 22 },
      { id: 'hard',   label: '💀 Hard',   spawnBase: 700,  speedBase: 4.5, healthDrain: 28 },
    ]

    // ── State ──────────────────────────────────────────────────
    const gameStarted        = ref(false)
    const isGameOver         = ref(false)
    const score              = ref(0)
    const health             = ref(100)
    const timer              = ref(0)
    const highScore          = ref(0)
    const selectedDifficulty = ref('normal')
    const hazards            = ref([])
    let   hazardIdCounter    = 0

    const player = reactive({
      x: boardWidth / 2 - PLAYER_SIZE / 2,
      y: boardHeight - PLAYER_SIZE - 10,
      size: PLAYER_SIZE,
    })

    // ── Input ──────────────────────────────────────────────────
    const keys = reactive({})

    function onKeyDown(e) { keys[e.key] = true }
    function onKeyUp(e)   { keys[e.key] = false }

    window.addEventListener('keydown', onKeyDown)
    window.addEventListener('keyup',   onKeyUp)

    // ── Loops & Intervals ──────────────────────────────────────
    let gameLoopId   = null
    let spawnId      = null
    let difficultyId = null

    function getDifficultyConfig() {
      return difficulties.find(d => d.id === selectedDifficulty.value)
    }

    function movePlayer() {
      const speed = PLAYER_SPEED
      if ((keys['ArrowLeft'] || keys['a'] || keys['A']) && player.x > 0)
        player.x = Math.max(0, player.x - speed)
      if ((keys['ArrowRight'] || keys['d'] || keys['D']) && player.x < boardWidth - player.size)
        player.x = Math.min(boardWidth - player.size, player.x + speed)
      if ((keys['ArrowUp'] || keys['w'] || keys['W']) && player.y > 0)
        player.y = Math.max(0, player.y - speed)
      if ((keys['ArrowDown'] || keys['s'] || keys['S']) && player.y < boardHeight - player.size)
        player.y = Math.min(boardHeight - player.size, player.y + speed)
    }

    function spawnHazard() {
      const cfg   = getDifficultyConfig()
      const types = ['meteor', 'laser', 'spike']
      const type  = types[Math.floor(Math.random() * types.length)]
      const size  = type === 'laser' ? 12 : 20 + Math.random() * 16

      hazards.value.push({
        id:    ++hazardIdCounter,
        x:     Math.random() * (boardWidth - size),
        y:     -size,
        size,
        type,
        speed: cfg.speedBase + Math.random() * 2 + score.value * 0.03,
        angle: (Math.random() - 0.5) * 1.2, // slight horizontal drift
      })
    }

    function checkCollision(h) {
      const px = player.x, py = player.y, ps = player.size
      const hx = h.x,      hy = h.y,     hs = h.size
      const margin = 6 // forgiveness pixels
      return (
        px + margin < hx + hs &&
        px + ps - margin > hx &&
        py + margin < hy + hs &&
        py + ps - margin > hy
      )
    }

    function runGameLoop() {
      movePlayer()

      // Move hazards
      hazards.value.forEach(h => {
        h.y += h.speed
        h.x += h.angle
      })

      // Collision detection
      const cfg = getDifficultyConfig()
      hazards.value = hazards.value.filter(h => {
        if (checkCollision(h)) {
          health.value = Math.max(0, health.value - cfg.healthDrain)
          return false // remove after hit
        }
        return h.y < boardHeight + 40 // remove off-screen
      })

      // Increment score
      score.value++

      // Game over check
      if (health.value <= 0) {
        triggerGameOver()
      }
    }

    function startSpawnLoop(interval) {
      clearInterval(spawnId)
      spawnId = setInterval(spawnHazard, interval)
    }

    function startGame() {
      const cfg = getDifficultyConfig()

      // Reset state
      score.value   = 0
      health.value  = 100
      timer.value   = 0
      hazards.value = []
      isGameOver.value  = false
      gameStarted.value = true
      player.x = boardWidth / 2 - PLAYER_SIZE / 2
      player.y = boardHeight - PLAYER_SIZE - 10

      // Game loop: ~60fps
      gameLoopId = setInterval(runGameLoop, 16)

      // Timer: every second
      difficultyId = setInterval(() => {
        timer.value++
        // Increase difficulty every 15 seconds
        if (timer.value % 15 === 0) {
          const newInterval = Math.max(300, cfg.spawnBase - timer.value * 12)
          startSpawnLoop(newInterval)
        }
      }, 1000)

      // Start spawning
      startSpawnLoop(cfg.spawnBase)
    }

    function triggerGameOver() {
      clearInterval(gameLoopId)
      clearInterval(spawnId)
      clearInterval(difficultyId)
      gameLoopId = null
      spawnId    = null
      difficultyId = null

      if (score.value > highScore.value) {
        highScore.value = score.value
      }

      isGameOver.value  = true
      gameStarted.value = false
    }

    // Persist high score to localStorage
    onMounted(() => {
      const saved = parseInt(localStorage.getItem('pixelforge.highScore') || '0', 10)
      if (!isNaN(saved)) highScore.value = saved
    })

    watch(highScore, (v) => {
      try { localStorage.setItem('pixelforge.highScore', String(v)) } catch (e) { /* ignore */ }
    })

    function restartGame() {
      isGameOver.value = false
      startGame()
    }

    function goToMenu() {
      isGameOver.value  = false
      gameStarted.value = false
    }

    onUnmounted(() => {
      clearInterval(gameLoopId)
      clearInterval(spawnId)
      clearInterval(difficultyId)
      window.removeEventListener('keydown', onKeyDown)
      window.removeEventListener('keyup',   onKeyUp)
    })

    return {
      gameStarted, isGameOver, score, health, timer,
      highScore, selectedDifficulty, difficulties,
      hazards, player, boardWidth, boardHeight,
      startGame, restartGame, goToMenu,
    }
  }
}
</script>

<style lang="scss">
@use 'sass:color';

// ── Variables ─────────────────────────────────────────────────
$bg-dark:    #080c14;
$bg-mid:     #0d1626;
$neon-cyan:  #00f5ff;
$neon-green: #39ff14;
$neon-red:   #ff2d55;
$neon-gold:  #ffd60a;
$neon-pink:  #ff006e;
$text-main:  #e0e8ff;

// ── Mixins ────────────────────────────────────────────────────
@mixin neon-glow($color, $spread: 8px) {
  box-shadow:
    0 0 $spread $color,
    0 0 ($spread * 2) $color,
    0 0 ($spread * 4) rgba($color, 0.4);
}

@mixin pixel-border($color) {
  border: 2px solid $color;
  @include neon-glow($color, 4px);
}

@mixin btn-base {
  font-family: 'Press Start 2P', monospace;
  cursor: pointer;
  border: none;
  transition: all 0.15s ease;
  &:hover { transform: scale(1.05); }
  &:active { transform: scale(0.97); }
}

// ── Global Reset ──────────────────────────────────────────────
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

body {
  background: $bg-dark;
  color: $text-main;
  font-family: 'Orbitron', sans-serif;
  overflow: hidden;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
}

#app {
  width: 100vw;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
}

// ── Game Wrapper ──────────────────────────────────────────────
.game-wrapper {
  position: relative;
  width: 600px;
  height: 480px;
  background: $bg-mid;
  @include pixel-border($neon-cyan);
  border-radius: 4px;
  overflow: hidden;
}

// ── CRT Scanlines overlay ─────────────────────────────────────
.scanlines {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 100;
  background: repeating-linear-gradient(
    to bottom,
    transparent,
    transparent 2px,
    rgba(0, 0, 0, 0.12) 2px,
    rgba(0, 0, 0, 0.12) 4px
  );
}

// ── Start Screen ──────────────────────────────────────────────
.start-screen {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100%;
  gap: 20px;
  padding: 20px;
  background: radial-gradient(ellipse at center, #0d1f3c 0%, $bg-dark 70%);

  .logo-area {
    text-align: center;
    .pixel-logo {
      font-family: 'Press Start 2P', monospace;
      font-size: 2.4rem;
      color: $neon-cyan;
      text-shadow: 0 0 10px $neon-cyan, 0 0 30px rgba($neon-cyan, 0.5);
      letter-spacing: 6px;
      &.accent {
        font-size: 1.6rem;
        color: $neon-green;
        text-shadow: 0 0 10px $neon-green, 0 0 30px rgba($neon-green, 0.5);
        margin-top: 4px;
      }
    }
    .studio-tag {
      font-size: 0.6rem;
      color: rgba($text-main, 0.4);
      letter-spacing: 4px;
      margin-top: 6px;
      text-transform: uppercase;
    }
  }

  .start-instructions {
    text-align: center;
    font-size: 0.65rem;
    color: rgba($text-main, 0.75);
    line-height: 2;
    @include pixel-border(rgba($neon-cyan, 0.3));
    padding: 14px 22px;
    border-radius: 4px;
    background: rgba(0,0,0,0.3);

    .difficulty-label {
      font-family: 'Press Start 2P', monospace;
      font-size: 0.55rem;
      color: $neon-gold;
      margin-top: 10px;
      margin-bottom: 4px;
    }

    .difficulty-buttons {
      display: flex;
      gap: 8px;
      justify-content: center;
      margin-top: 6px;

      .diff-btn {
        @include btn-base;
        font-size: 0.5rem;
        padding: 6px 10px;
        background: rgba(0,0,0,0.5);
        color: $text-main;
        @include pixel-border(rgba($neon-cyan, 0.3));
        border-radius: 3px;

        &.active {
          background: rgba($neon-gold, 0.15);
          color: $neon-gold;
          @include pixel-border($neon-gold);
        }
      }
    }
  }

  .start-btn {
    @include btn-base;
    font-size: 0.85rem;
    padding: 14px 28px;
    background: linear-gradient(135deg, color.adjust($neon-green, $lightness: -20%), color.adjust($neon-cyan, $lightness: -20%));
    color: $bg-dark;
    @include neon-glow($neon-green);
    border-radius: 3px;
    animation: pulse-btn 1.4s ease-in-out infinite;
  }

  .high-score-display {
    font-family: 'Press Start 2P', monospace;
    font-size: 0.6rem;
    color: $neon-gold;
    text-shadow: 0 0 8px $neon-gold;
  }
}

@keyframes pulse-btn {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.04); }
}
</style>
