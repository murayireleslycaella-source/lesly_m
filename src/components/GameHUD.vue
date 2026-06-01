<template>
  <div class="hud">
    <!-- Score -->
    <div class="hud-block score-block">
      <span class="hud-label">SCORE</span>
      <span class="hud-value score-val">{{ score }}</span>
    </div>

    <!-- Health Bar -->
    <div class="hud-block health-block">
      <span class="hud-label">HEALTH</span>
      <div class="health-bar-track">
        <div
          class="health-bar-fill"
          :style="{ width: health + '%' }"
          :class="healthClass"
        ></div>
        <span class="health-text">{{ health }}%</span>
      </div>
    </div>

    <!-- Timer -->
    <div class="hud-block timer-block">
      <span class="hud-label">TIME</span>
      <span class="hud-value">{{ formattedTime }}</span>
    </div>

    <!-- High Score -->
    <div class="hud-block hs-block">
      <span class="hud-label">BEST</span>
      <span class="hud-value hs-val">{{ highScore }}</span>
    </div>
  </div>
</template>

<script>
import { computed } from 'vue'

export default {
  name: 'GameHUD',
  props: {
    score:     { type: Number, required: true },
    health:    { type: Number, required: true },
    timer:     { type: Number, required: true },
    highScore: { type: Number, required: true },
  },
  setup(props) {
    const healthClass = computed(() => {
      if (props.health > 60) return 'health-high'
      if (props.health > 30) return 'health-mid'
      return 'health-low'
    })

    const formattedTime = computed(() => {
      const m = Math.floor(props.timer / 60).toString().padStart(2, '0')
      const s = (props.timer % 60).toString().padStart(2, '0')
      return `${m}:${s}`
    })

    return { healthClass, formattedTime }
  }
}
</script>

<style lang="scss" scoped>
@use 'sass:color';

$neon-cyan:  #00f5ff;
$neon-green: #39ff14;
$neon-red:   #ff2d55;
$neon-gold:  #ffd60a;
$neon-orange:#ff7900;
$bg-hud:     rgba(5, 12, 25, 0.92);
$text-dim:   rgba(200, 220, 255, 0.5);

@mixin hud-neon($color) {
  color: $color;
  text-shadow: 0 0 6px $color, 0 0 12px rgba($color, 0.4);
}

.hud {
  position: absolute;
  top: 0; left: 0; right: 0;
  z-index: 10;
  display: flex;
  align-items: center;
  gap: 0;
  background: $bg-hud;
  border-bottom: 1px solid rgba($neon-cyan, 0.25);
  height: 46px;
  padding: 0 8px;

  .hud-block {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    flex: 1;
    height: 100%;
    border-right: 1px solid rgba($neon-cyan, 0.1);
    padding: 0 6px;

    &:last-child { border-right: none; }
  }

  .hud-label {
    font-family: 'Press Start 2P', monospace;
    font-size: 0.38rem;
    color: $text-dim;
    letter-spacing: 2px;
    line-height: 1;
    margin-bottom: 3px;
  }

  .hud-value {
    font-family: 'Press Start 2P', monospace;
    font-size: 0.7rem;
    @include hud-neon($neon-cyan);
  }

  // Score block
  .score-block .score-val { @include hud-neon($neon-green); font-size: 0.8rem; }

  // High score
  .hs-block .hs-val { @include hud-neon($neon-gold); }

  // Health
  .health-block {
    flex: 2;

    .health-bar-track {
      position: relative;
      width: 100%;
      height: 12px;
      background: rgba(255,255,255,0.08);
      border-radius: 2px;
      border: 1px solid rgba($neon-cyan, 0.2);
      overflow: hidden;

      .health-bar-fill {
        height: 100%;
        border-radius: 2px;
        transition: width 0.2s ease, background-color 0.3s ease;

        &.health-high {
          background: linear-gradient(90deg, $neon-green, color.adjust($neon-green, $lightness: 15%));
          box-shadow: 0 0 6px $neon-green;
        }
        &.health-mid {
          background: linear-gradient(90deg, $neon-orange, color.adjust($neon-orange, $lightness: 10%));
          box-shadow: 0 0 6px $neon-orange;
        }
        &.health-low {
          background: linear-gradient(90deg, $neon-red, color.adjust($neon-red, $lightness: 10%));
          box-shadow: 0 0 6px $neon-red;
          animation: pulse-red 0.5s ease-in-out infinite;
        }
      }

      .health-text {
        position: absolute;
        right: 4px;
        top: 50%;
        transform: translateY(-50%);
        font-family: 'Press Start 2P', monospace;
        font-size: 0.38rem;
        color: rgba(255,255,255,0.8);
        pointer-events: none;
      }
    }
  }
}

@keyframes pulse-red {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.6; }
}
</style>
