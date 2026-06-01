<template>
  <div class="gameover-overlay">
    <div class="gameover-card">
      <div class="go-title">GAME OVER</div>
      <div class="go-subtitle">Your ship was destroyed</div>

      <div class="stats-grid">
        <div class="stat-row">
          <span class="stat-label">FINAL SCORE</span>
          <span class="stat-value score-color">{{ score }}</span>
        </div>
        <div class="stat-row">
          <span class="stat-label">TIME SURVIVED</span>
          <span class="stat-value">{{ formattedTime }}</span>
        </div>
        <div class="stat-row" v-if="isNewRecord">
          <span class="stat-label new-record">🏆 NEW RECORD!</span>
          <span class="stat-value gold">{{ highScore }}</span>
        </div>
        <div class="stat-row" v-else>
          <span class="stat-label">BEST SCORE</span>
          <span class="stat-value gold">{{ highScore }}</span>
        </div>
      </div>

      <div class="go-buttons">
        <button class="go-btn restart-btn" @click="$emit('restart')">
          ▶ PLAY AGAIN
        </button>
        <button class="go-btn menu-btn" @click="$emit('menu')">
          ⌂ MENU
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import { computed } from 'vue'

export default {
  name: 'GameOver',
  emits: ['restart', 'menu'],
  props: {
    score:     { type: Number, required: true },
    highScore: { type: Number, required: true },
    timer:     { type: Number, required: true },
  },
  setup(props) {
    const formattedTime = computed(() => {
      const m = Math.floor(props.timer / 60).toString().padStart(2, '0')
      const s = (props.timer % 60).toString().padStart(2, '0')
      return `${m}:${s}`
    })

    const isNewRecord = computed(() => props.score > 0 && props.score >= props.highScore)

    return { formattedTime, isNewRecord }
  }
}
</script>

<style lang="scss" scoped>
@use 'sass:color';

$neon-cyan:  #00f5ff;
$neon-green: #39ff14;
$neon-red:   #ff2d55;
$neon-gold:  #ffd60a;
$bg-dark:    #080c14;

@mixin glow($color, $spread: 8px) {
  box-shadow: 0 0 $spread $color, 0 0 ($spread * 2.5) rgba($color, 0.4);
}

.gameover-overlay {
  position: absolute;
  inset: 0;
  z-index: 50;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(8, 12, 20, 0.88);
  backdrop-filter: blur(3px);
  animation: fade-in 0.4s ease;
}

.gameover-card {
  width: 360px;
  padding: 30px 28px;
  background: linear-gradient(160deg, #0d1f3c, #080c14);
  border: 2px solid $neon-red;
  @include glow($neon-red, 10px);
  border-radius: 4px;
  text-align: center;
  animation: slide-in 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);

  .go-title {
    font-family: 'Press Start 2P', monospace;
    font-size: 1.6rem;
    color: $neon-red;
    text-shadow: 0 0 12px $neon-red, 0 0 30px rgba($neon-red, 0.4);
    letter-spacing: 4px;
    margin-bottom: 6px;
  }

  .go-subtitle {
    font-size: 0.6rem;
    color: rgba(200, 220, 255, 0.4);
    letter-spacing: 2px;
    margin-bottom: 24px;
  }

  .stats-grid {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-bottom: 24px;
    padding: 16px;
    background: rgba(0,0,0,0.3);
    border: 1px solid rgba($neon-cyan, 0.15);
    border-radius: 3px;

    .stat-row {
      display: flex;
      justify-content: space-between;
      align-items: center;

      .stat-label {
        font-family: 'Press Start 2P', monospace;
        font-size: 0.42rem;
        color: rgba(200, 220, 255, 0.5);
        letter-spacing: 1px;

        &.new-record { color: $neon-gold; text-shadow: 0 0 8px $neon-gold; }
      }

      .stat-value {
        font-family: 'Press Start 2P', monospace;
        font-size: 0.65rem;
        color: $neon-cyan;
        text-shadow: 0 0 8px $neon-cyan;

        &.score-color { color: $neon-green; text-shadow: 0 0 8px $neon-green; font-size: 0.8rem; }
        &.gold        { color: $neon-gold;  text-shadow: 0 0 8px $neon-gold; }
      }
    }
  }

  .go-buttons {
    display: flex;
    gap: 12px;
    justify-content: center;

    .go-btn {
      font-family: 'Press Start 2P', monospace;
      font-size: 0.6rem;
      padding: 12px 18px;
      border: none;
      border-radius: 3px;
      cursor: pointer;
      transition: all 0.15s ease;

      &:hover  { transform: scale(1.06); }
      &:active { transform: scale(0.97); }
    }

    .restart-btn {
      background: linear-gradient(135deg, color.adjust($neon-green, $lightness: -25%), color.adjust($neon-cyan, $lightness: -25%));
      color: $bg-dark;
      @include glow($neon-green, 6px);
    }

    .menu-btn {
      background: rgba(255,255,255,0.07);
      color: rgba(200,220,255,0.7);
      border: 1px solid rgba($neon-cyan, 0.3);
    }
  }
}

@keyframes fade-in {
  from { opacity: 0; }
  to   { opacity: 1; }
}

@keyframes slide-in {
  from { transform: scale(0.7); opacity: 0; }
  to   { transform: scale(1);   opacity: 1; }
}
</style>
