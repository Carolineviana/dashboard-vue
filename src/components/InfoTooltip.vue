<template>
  <div class="info-tooltip relative group">
    <!-- Ícone de informação -->
    <div class="info-icon cursor-help">
      <svg 
        width="16" 
        height="16" 
        viewBox="0 0 24 24" 
        fill="none" 
        stroke="currentColor" 
        stroke-width="2"
        class="text-gray-400 hover:text-gray-300 transition-colors"
      >
        <circle cx="12" cy="12" r="10"></circle>
        <path d="M9,9h0a3,3,0,0,1,6,0c0,2-3,3-3,3"></path>
        <path d="M12,17h.01"></path>
      </svg>
    </div>
    
    <!-- Tooltip -->
    <div class="tooltip-content absolute bottom-full left-1/2 transform -translate-x-1/2 mb-3 px-4 py-3 bg-gray-800 border border-gray-700 text-white text-sm rounded-lg shadow-xl opacity-0 group-hover:opacity-100 transition-all duration-300 pointer-events-none z-20 w-80">
      <div class="tooltip-arrow absolute top-full left-1/2 transform -translate-x-1/2 border-l-4 border-r-4 border-t-4 border-l-transparent border-r-transparent border-t-gray-800"></div>
      <p class="leading-relaxed">{{ description }}</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'InfoTooltip',
  props: {
    description: {
      type: String,
      required: true
    }
  }
}
</script>

<style scoped>
.tooltip-content {
  font-size: 0.875rem;
  line-height: 1.4;
  max-width: 20rem;
  min-height: fit-content;
  word-wrap: break-word;
  white-space: normal;
}

.tooltip-arrow {
  width: 0;
  height: 0;
}

/* Responsividade para telas menores */
@media (max-width: 768px) {
  .tooltip-content {
    max-width: 16rem;
    font-size: 0.8rem;
  }
}
</style>
