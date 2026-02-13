<template>
  <div class="circular-progress flex items-center justify-center w-full h-full">
    <div class="relative w-24 h-24">
      <svg class="w-24 h-24 transform -rotate-90" viewBox="0 0 100 100">
        <!-- Gradient Definitions -->
        <defs>
          <linearGradient id="circularGradientCyan" x1="0%" y1="0%" x2="100%" y2="0%">
            <stop offset="0%" style="stop-color:#06b6d4;stop-opacity:1" />
            <stop offset="100%" style="stop-color:#0891b2;stop-opacity:1" />
          </linearGradient>
          <linearGradient id="circularGradientPurple" x1="0%" y1="0%" x2="100%" y2="0%">
            <stop offset="0%" style="stop-color:#8b5cf6;stop-opacity:1" />
            <stop offset="100%" style="stop-color:#7c3aed;stop-opacity:1" />
          </linearGradient>
        </defs>
        
        <!-- Background circle -->
        <circle
          cx="50"
          cy="50"
          r="40"
          stroke="rgba(75, 85, 99, 0.3)"
          stroke-width="8"
          fill="none"
          class="drop-shadow-sm"
        />
        
        <!-- Progress circle -->
        <circle
          cx="50"
          cy="50"
          r="40"
          :stroke="strokeColor"
          stroke-width="8"
          fill="none"
          stroke-linecap="round"
          :stroke-dasharray="circumference"
          :stroke-dashoffset="strokeDashoffset"
          class="transition-all duration-1000 ease-out drop-shadow-lg"
          style="filter: drop-shadow(0 0 8px rgba(6, 182, 212, 0.5))"
        />
      </svg>
      
      <!-- Percentage text -->
      <div class="absolute inset-0 flex items-center justify-center">
        <span class="text-2xl font-bold text-white animate-pulse">
          {{ animatedPercentage }}%
        </span>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CircularProgress',
  props: {
    percentage: {
      type: Number,
      required: true,
      validator: (value) => value >= 0 && value <= 100
    },
    color: {
      type: String,
      default: 'cyan'
    }
  },
  data() {
    return {
      animatedPercentage: 0,
      radius: 40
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
    strokeColor() {
      return this.color === 'cyan' 
        ? 'url(#circularGradientCyan)' 
        : 'url(#circularGradientPurple)'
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
.circular-progress svg {
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.3));
}
</style>
