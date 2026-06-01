<template>
  <div class="board-container">
    <svg
      :width="boardWidth"
      :height="boardHeight - 46"
      class="game-svg"
      :viewBox="`0 0 ${boardWidth} ${boardHeight - 46}`"
    >
      <!-- Starfield background -->
      <rect width="100%" height="100%" fill="#080c14" />

      <!-- Stars (static decorative) -->
      <circle v-for="s in stars" :key="s.id"
        :cx="s.x" :cy="s.y" :r="s.r"
        :fill="s.color" :opacity="s.opacity"
      />

      <!-- Grid lines (subtle) -->
      <line v-for="gx in gridLines.x" :key="'gx'+gx"
        :x1="gx" y1="0" :x2="gx" :y2="boardHeight - 46"
        stroke="rgba(0,245,255,0.04)" stroke-width="1"
      />
      <line v-for="gy in gridLines.y" :key="'gy'+gy"
        x1="0" :y1="gy" :x2="boardWidth" :y2="gy"
        stroke="rgba(0,245,255,0.04)" stroke-width="1"
      />

      <!-- Hazards -->
      <g v-for="h in hazards" :key="h.id">
        <!-- Meteor -->
        <template v-if="h.type === 'meteor'">
          <circle
            :cx="h.x + h.size/2" :cy="h.y + h.size/2" :r="h.size/2"
            fill="#ff4400" opacity="0.9"
          />
          <circle
            :cx="h.x + h.size/2" :cy="h.y + h.size/2" :r="h.size/2 - 4"
            fill="#ff7700"
          />
          <circle
            :cx="h.x + h.size/2 - 3" :cy="h.y + h.size/2 - 3" :r="3"
            fill="#ffaa00" opacity="0.8"
          />
          <!-- Trail -->
          <line
            :x1="h.x + h.size/2" :y1="h.y"
            :x2="h.x + h.size/2" :y2="h.y - h.size"
            stroke="rgba(255,100,0,0.4)" stroke-width="3"
          />
        </template>

        <!-- Laser beam -->
        <template v-else-if="h.type === 'laser'">
          <rect
            :x="h.x" :y="h.y" :width="h.size" :height="60"
            fill="rgba(255, 0, 110, 0.15)"
            rx="2"
          />
          <rect
            :x="h.x + h.size/2 - 2" :y="h.y" width="4" :height="60"
            fill="#ff006e"
            rx="2"
          />
          <rect
            :x="h.x + h.size/2 - 1" :y="h.y" width="2" :height="60"
            fill="white" opacity="0.7"
            rx="1"
          />
        </template>

        <!-- Spike -->
        <template v-else>
          <polygon
            :points="spikePoints(h)"
            fill="#a855f7"
            stroke="#d946ef"
            stroke-width="1.5"
          />
          <polygon
            :points="spikeInnerPoints(h)"
            fill="#d946ef"
            opacity="0.7"
          />
        </template>
      </g>

      <!-- Player (SVG character) -->
      <g :transform="`translate(${player.x}, ${player.y})`">
        <!-- Body glow -->
        <circle
          :cx="player.size/2" :cy="player.size/2" :r="player.size/2 + 4"
          fill="rgba(57,255,20,0.15)"
        />
        <!-- Ship body -->
        <polygon
          :points="`${player.size/2},2 ${player.size-4},${player.size-6} ${player.size/2},${player.size-10} 4,${player.size-6}`"
          fill="#1a3a1a"
          stroke="#39ff14"
          stroke-width="2"
        />
        <!-- Cockpit -->
        <ellipse
          :cx="player.size/2" :cy="player.size/2 - 2" rx="5" ry="7"
          fill="#00f5ff"
          opacity="0.85"
        />
        <!-- Engine glow -->
        <ellipse
          :cx="player.size/2" :cy="player.size - 8" rx="5" ry="3"
          fill="#39ff14"
          opacity="0.9"
        />
        <ellipse
          :cx="player.size/2" :cy="player.size - 6" rx="3" ry="2"
          fill="white"
          opacity="0.6"
        />
        <!-- Wing accents -->
        <line x1="4" :y1="player.size-6" :x2="4" :y2="player.size-12"
          stroke="#39ff14" stroke-width="1.5" opacity="0.7"
        />
        <line :x1="player.size-4" :y1="player.size-6" :x2="player.size-4" :y2="player.size-12"
          stroke="#39ff14" stroke-width="1.5" opacity="0.7"
        />
      </g>
    </svg>
  </div>
</template>

<script>
import { computed } from 'vue'

export default {
  name: 'GameBoard',
  props: {
    hazards:     { type: Array,  required: true },
    player:      { type: Object, required: true },
    boardWidth:  { type: Number, required: true },
    boardHeight: { type: Number, required: true },
  },

  setup(props) {
    // Static stars
    const stars = Array.from({ length: 60 }, (_, i) => ({
      id: i,
      x: Math.random() * 600,
      y: Math.random() * 434,
      r: Math.random() * 1.5 + 0.3,
      opacity: Math.random() * 0.7 + 0.2,
      color: Math.random() > 0.8 ? '#00f5ff' : Math.random() > 0.5 ? '#a5b4fc' : 'white',
    }))

    // Grid lines
    const gridLines = {
      x: Array.from({ length: 12 }, (_, i) => i * 50),
      y: Array.from({ length: 10 }, (_, i) => i * 48),
    }

    function spikePoints(h) {
      const cx = h.x + h.size / 2
      const cy = h.y + h.size / 2
      const r  = h.size / 2
      const pts = []
      for (let i = 0; i < 6; i++) {
        const angle = (i * Math.PI * 2) / 6 - Math.PI / 2
        const outerR = i % 2 === 0 ? r : r * 0.5
        pts.push(`${cx + Math.cos(angle) * outerR},${cy + Math.sin(angle) * outerR}`)
      }
      return pts.join(' ')
    }

    function spikeInnerPoints(h) {
      const cx = h.x + h.size / 2
      const cy = h.y + h.size / 2
      const r  = h.size / 4
      const pts = []
      for (let i = 0; i < 6; i++) {
        const angle = (i * Math.PI * 2) / 6 - Math.PI / 2
        const outerR = i % 2 === 0 ? r : r * 0.5
        pts.push(`${cx + Math.cos(angle) * outerR},${cy + Math.sin(angle) * outerR}`)
      }
      return pts.join(' ')
    }

    return { stars, gridLines, spikePoints, spikeInnerPoints }
  }
}
</script>

<style lang="scss" scoped>
.board-container {
  position: absolute;
  top: 46px;
  left: 0;
  right: 0;
  bottom: 0;
  overflow: hidden;
}

.game-svg {
  display: block;
  width: 100%;
  height: 100%;
}
</style>
