<template>
  <div class="line-chart w-full h-full">
    <svg 
      :width="width" 
      :height="height" 
      viewBox="0 0 300 120"
      class="w-full h-full"
    >
      <!-- Gradient Definitions -->
      <defs>
        <linearGradient id="cyanGradient" x1="0%" y1="0%" x2="100%" y2="0%">
          <stop offset="0%" :style="`stop-color:#06b6d4;stop-opacity:1`" />
          <stop offset="100%" :style="`stop-color:#0891b2;stop-opacity:1`" />
        </linearGradient>
        <linearGradient id="purpleGradient" x1="0%" y1="0%" x2="100%" y2="0%">
          <stop offset="0%" :style="`stop-color:#8b5cf6;stop-opacity:1`" />
          <stop offset="100%" :style="`stop-color:#7c3aed;stop-opacity:1`" />
        </linearGradient>
        <linearGradient id="orangeGradient" x1="0%" y1="0%" x2="100%" y2="0%">
          <stop offset="0%" :style="`stop-color:#f59e0b;stop-opacity:1`" />
          <stop offset="100%" :style="`stop-color:#d97706;stop-opacity:1`" />
        </linearGradient>
        <linearGradient id="areaGradientCyan" x1="0%" y1="0%" x2="0%" y2="100%">
          <stop offset="0%" :style="`stop-color:#06b6d4;stop-opacity:0.3`" />
          <stop offset="100%" :style="`stop-color:#06b6d4;stop-opacity:0`" />
        </linearGradient>
        <linearGradient id="areaGradientPurple" x1="0%" y1="0%" x2="0%" y2="100%">
          <stop offset="0%" :style="`stop-color:#8b5cf6;stop-opacity:0.3`" />
          <stop offset="100%" :style="`stop-color:#8b5cf6;stop-opacity:0`" />
        </linearGradient>
        <linearGradient id="areaGradientOrange" x1="0%" y1="0%" x2="0%" y2="100%">
          <stop offset="0%" :style="`stop-color:#f59e0b;stop-opacity:0.3`" />
          <stop offset="100%" :style="`stop-color:#f59e0b;stop-opacity:0`" />
        </linearGradient>
      </defs>

      <!-- Area under the curve -->
      <path 
        :d="areaPath" 
        :fill="areaGradient"
        class="animate-pulse"
      />

      <!-- Main line -->
      <path 
        :d="linePath" 
        :stroke="strokeColor"
        stroke-width="3"
        fill="none"
        stroke-linecap="round"
        stroke-linejoin="round"
        class="animate-fade-in-up"
        style="animation-duration: 1s;"
      />

      <!-- Data points -->
      <g v-for="(point, index) in normalizedData" :key="index">
        <circle 
          :cx="point.x" 
          :cy="point.y" 
          r="4"
          :fill="strokeColor"
          class="animate-pulse"
          :style="`animation-delay: ${index * 0.1}s`"
        />
        <circle 
          :cx="point.x" 
          :cy="point.y" 
          r="2"
          fill="white"
          class="animate-pulse"
          :style="`animation-delay: ${index * 0.1}s`"
        />
      </g>
    </svg>
  </div>
</template>

<script>
export default {
  name: 'LineChart',
  props: {
    data: {
      type: Array,
      required: true
    },
    color: {
      type: String,
      default: 'cyan'
    },
    width: {
      type: Number,
      default: 300
    },
    height: {
      type: Number,
      default: 120
    }
  },
  computed: {
    normalizedData() {
      if (!this.data || this.data.length === 0) return []
      
      const padding = 20
      const chartWidth = this.width - padding * 2
      const chartHeight = this.height - padding * 2
      
      const maxY = Math.max(...this.data.map(d => d.y))
      const minY = Math.min(...this.data.map(d => d.y))
      const maxX = Math.max(...this.data.map(d => d.x))
      const minX = Math.min(...this.data.map(d => d.x))
      
      return this.data.map(point => ({
        x: padding + ((point.x - minX) / (maxX - minX)) * chartWidth,
        y: padding + chartHeight - ((point.y - minY) / (maxY - minY)) * chartHeight
      }))
    },
    linePath() {
      if (this.normalizedData.length === 0) return ''
      
      const path = this.normalizedData.reduce((acc, point, index) => {
        if (index === 0) {
          return `M ${point.x} ${point.y}`
        } else {
          const prevPoint = this.normalizedData[index - 1]
          const cpx1 = prevPoint.x + (point.x - prevPoint.x) * 0.4
          const cpy1 = prevPoint.y
          const cpx2 = prevPoint.x + (point.x - prevPoint.x) * 0.6
          const cpy2 = point.y
          
          return `${acc} C ${cpx1} ${cpy1}, ${cpx2} ${cpy2}, ${point.x} ${point.y}`
        }
      }, '')
      
      return path
    },
    areaPath() {
      if (this.normalizedData.length === 0) return ''
      
      const linePath = this.linePath
      const firstPoint = this.normalizedData[0]
      const lastPoint = this.normalizedData[this.normalizedData.length - 1]
      
      return `${linePath} L ${lastPoint.x} ${this.height - 20} L ${firstPoint.x} ${this.height - 20} Z`
    },
    strokeColor() {
      const gradients = {
        cyan: 'url(#cyanGradient)',
        purple: 'url(#purpleGradient)',
        orange: 'url(#orangeGradient)'
      }
      return gradients[this.color] || gradients.cyan
    },
    areaGradient() {
      const gradients = {
        cyan: 'url(#areaGradientCyan)',
        purple: 'url(#areaGradientPurple)',
        orange: 'url(#areaGradientOrange)'
      }
      return gradients[this.color] || gradients.cyan
    }
  }
}
</script>

<style scoped>
.line-chart {
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.3));
}
</style>
