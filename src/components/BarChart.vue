<template>
  <div class="bar-chart w-full h-full">
    <svg 
      :width="width" 
      :height="height" 
      viewBox="0 0 300 120"
      class="w-full h-full"
    >
      <!-- Background grid lines -->
      <g class="grid-lines" opacity="0.1">
        <line v-for="i in 5" :key="i" 
          :x1="40" 
          :x2="280" 
          :y1="20 + (i-1) * 20" 
          :y2="20 + (i-1) * 20" 
          stroke="white" 
          stroke-width="1"
        />
      </g>

      <!-- Days labels -->
      <g class="x-axis-labels">
        <text v-for="(day, index) in days" :key="index"
          :x="60 + index * 32"
          :y="110"
          fill="#9CA3AF"
          text-anchor="middle"
          font-size="10"
          font-family="Inter"
        >
          {{ day }}
        </text>
      </g>

      <!-- Bars -->
      <g class="bars">
        <rect v-for="(value, index) in normalizedData" :key="index"
          :x="50 + index * 32"
          :y="100 - value.height"
          :width="20"
          :height="value.height"
          :fill="getBarColor(index)"
          rx="2"
          class="animate-fade-in-up"
          :style="`animation-delay: ${index * 0.1}s`"
        />
      </g>
    </svg>
  </div>
</template>

<script>
export default {
  name: 'BarChart',
  props: {
    data: {
      type: Array,
      required: true
    },
    days: {
      type: Array,
      default: () => ['Mo', 'Tu', 'We', 'Th', 'Fr', 'Sa', 'Su']
    },
    colors: {
      type: Array,
      default: () => ['#3B82F6', '#6366F1', '#8B5CF6', '#EC4899', '#EF4444', '#F59E0B', '#10B981']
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
      
      const maxValue = Math.max(...this.data)
      const maxHeight = 80
      
      return this.data.map(value => ({
        height: (value / maxValue) * maxHeight
      }))
    }
  },
  methods: {
    getBarColor(index) {
      return this.colors[index % this.colors.length]
    }
  }
}
</script>

<style scoped>
.bar-chart {
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.3));
}
</style>
