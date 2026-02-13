<template>
  <div class="advanced-circular-progress flex flex-col items-center justify-center w-full h-full">
    <!-- Circular Progress -->
    <div class="relative mb-4">
      <svg class="w-28 h-28 transform -rotate-90" viewBox="0 0 120 120">
        <!-- Gradient Definitions -->
        <defs>
          <linearGradient :id="`gradient-${color}`" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" :style="gradientStart" />
            <stop offset="100%" :style="gradientEnd" />
          </linearGradient>
        </defs>
        
        <!-- Background circle -->
        <circle
          cx="60"
          cy="60"
          r="45"
          stroke="rgba(75, 85, 99, 0.2)"
          stroke-width="10"
          fill="none"
        />
        
        <!-- Progress circle -->
        <circle
          cx="60"
          cy="60"
          r="45"
          :stroke="`url(#gradient-${color})`"
          stroke-width="10"
          fill="none"
          stroke-linecap="round"
          :stroke-dasharray="circumference"
          :stroke-dashoffset="strokeDashoffset"
          class="transition-all duration-1000 ease-out"
          :style="`filter: drop-shadow(0 0 12px ${glowColor})`"
        />
      </svg>
      
      <!-- Percentage text -->
      <div class="absolute inset-0 flex items-center justify-center">
        <span class="text-3xl font-bold text-white">
          {{ animatedPercentage }}%
        </span>
      </div>
    </div>

    <!-- Data Values -->
    <div class="flex space-x-6 text-sm">
      <div class="flex items-center space-x-2">
        <div 
          class="w-3 h-3 rounded-full"
          :style="`background: ${primaryColor}`"
        ></div>
        <span class="text-white font-medium">{{ primaryValue.toLocaleString() }}</span>
      </div>
      <div class="flex items-center space-x-2">
        <div class="w-3 h-3 rounded-full bg-gray-500"></div>
        <span class="text-gray-400 font-medium">{{ secondaryValue.toLocaleString() }}</span>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'AdvancedCircularProgress',
  props: {
    percentage: {
      type: Number,
      required: true,
      validator: (value) => value >= 0 && value <= 100
    },
    color: {
      type: String,
      default: 'blue'
    },
    primaryValue: {
      type: Number,
      required: true
    },
    secondaryValue: {
      type: Number,
      required: true
    }
  },
  data() {
    return {
      animatedPercentage: 0,
      radius: 45
    }
  },
  computed: {
    circumference() {
      return 2 * Math.PI * this.radius
    },
    strokeDashoffset() {
      const progress = this.animatedPercentage / 100
      return this.circumference - (progress * this.circumference)
    },
    gradientStart() {
      const colors = {
        blue: 'stop-color:#3B82F6;stop-opacity:1',
        orange: 'stop-color:#F59E0B;stop-opacity:1',
        pink: 'stop-color:#EC4899;stop-opacity:1'
      }
      return colors[this.color] || colors.blue
    },
    gradientEnd() {
      const colors = {
        blue: 'stop-color:#1D4ED8;stop-opacity:1',
        orange: 'stop-color:#D97706;stop-opacity:1',
        pink: 'stop-color:#BE185D;stop-opacity:1'
      }
      return colors[this.color] || colors.blue
    },
    primaryColor() {
      const colors = {
        blue: '#3B82F6',
        orange: '#F59E0B',
        pink: '#EC4899'
      }
      return colors[this.color] || colors.blue
    },
    glowColor() {
      const colors = {
        blue: 'rgba(59, 130, 246, 0.5)',
        orange: 'rgba(245, 158, 11, 0.5)',
        pink: 'rgba(236, 72, 153, 0.5)'
      }
      return colors[this.color] || colors.blue
    }
  },
  mounted() {
    this.animateProgress()
  },
  methods: {
    animateProgress() {
      const duration = 1500
      const steps = 60
      const stepDuration = duration / steps
      const stepSize = this.percentage / steps
      
      let currentStep = 0
      
      const animate = () => {
        if (currentStep < steps) {
          this.animatedPercentage = Math.min(
            Math.round(stepSize * currentStep), 
            this.percentage
          )
          currentStep++
          setTimeout(animate, stepDuration)
        } else {
          this.animatedPercentage = this.percentage
        }
      }
      
      animate()
    }
  }
}
</script>

<style scoped>
.advanced-circular-progress svg {
  filter: drop-shadow(0 4px 12px rgba(0, 0, 0, 0.4));
}
</style>
