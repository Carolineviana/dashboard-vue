<template>
  <div class="metric-card bg-gray-800/50 backdrop-blur-sm rounded-2xl p-6 border border-gray-700/50 hover:border-gray-600/50 transition-all duration-300 hover:shadow-2xl">
    <!-- Header -->
    <div class="flex items-center justify-between mb-4">
      <div class="flex items-center space-x-2">
        <h3 class="text-gray-400 text-sm font-medium">{{ title }}</h3>
        <InfoTooltip v-if="description" :description="description" />
      </div>
      <div v-if="change !== undefined" class="flex items-center space-x-1">
        <div 
          :class="[
            'w-0 h-0 border-l-4 border-r-4 border-l-transparent border-r-transparent',
            change > 0 
              ? 'border-b-4 border-b-green-400' 
              : 'border-t-4 border-t-red-400'
          ]"
        ></div>
        <span 
          :class="[
            'text-xs font-medium',
            change > 0 ? 'text-green-400' : 'text-red-400'
          ]"
        >
          {{ changeText }}
        </span>
      </div>
    </div>

    <!-- Value -->
    <div class="mb-6">
      <span class="text-3xl md:text-4xl font-bold text-white">
        {{ prefix }}{{ value }}{{ suffix }}
      </span>
    </div>

    <!-- Chart Area -->
    <div class="h-32 flex items-center justify-center">
      <slot />
    </div>

    <!-- Optional explanation text -->
    <div v-if="explanation" class="mt-4 pt-4 border-t border-gray-700/30">
      <p class="text-xs text-gray-500 leading-relaxed">
        {{ explanation }}
      </p>
    </div>
  </div>
</template>

<script>
import InfoTooltip from './InfoTooltip.vue'

export default {
  name: 'MetricCard',
  components: {
    InfoTooltip
  },
  props: {
    title: {
      type: String,
      required: true
    },
    value: {
      type: [Number, String],
      required: true
    },
    prefix: {
      type: String,
      default: ''
    },
    suffix: {
      type: String,
      default: ''
    },
    change: {
      type: Number,
      default: undefined
    },
    changeText: {
      type: String,
      default: ''
    },
    color: {
      type: String,
      default: 'cyan'
    },
    description: {
      type: String,
      default: ''
    },
    explanation: {
      type: String,
      default: ''
    }
  }
}
</script>

<style scoped>
.metric-card {
  background: linear-gradient(135deg, rgba(17, 24, 39, 0.8) 0%, rgba(31, 41, 55, 0.6) 100%);
  backdrop-filter: blur(10px);
}

.metric-card:hover {
  transform: translateY(-2px);
}
</style>
