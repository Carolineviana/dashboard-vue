<template>
  <div class="stats-summary bg-gray-800/30 backdrop-blur-sm rounded-xl p-6 border border-gray-700/30 mb-8">
    <div class="flex flex-wrap justify-between items-center gap-4">
      <div class="flex items-center space-x-4">
        <div class="flex items-center space-x-2">
          <div class="w-3 h-3 rounded-full bg-green-400 animate-pulse"></div>
          <span class="text-sm text-gray-400">Sistema Operacional</span>
        </div>
        <div class="text-sm text-gray-500">
          Última atualização: {{ lastUpdate }}
        </div>
      </div>
      
      <div class="flex items-center space-x-6 text-sm">
        <div class="text-center">
          <div class="text-white font-bold">{{ totalMetrics }}</div>
          <div class="text-gray-400">Métricas</div>
        </div>
        <div class="text-center">
          <div class="text-green-400 font-bold">{{ activeAlerts }}</div>
          <div class="text-gray-400">Alertas</div>
        </div>
        <div class="text-center">
          <div class="text-cyan-400 font-bold">{{ performance }}%</div>
          <div class="text-gray-400">Performance</div>
        </div>
      </div>
    </div>
    
    <div class="mt-4 pt-4 border-t border-gray-700/20">
      <p class="text-xs text-gray-500 leading-relaxed">
        <strong>Resumo Executivo:</strong> 
        Dashboard consolidado exibindo métricas de performance, vendas e engajamento. 
        Os dados são atualizados em tempo real e incluem comparações com períodos anteriores para análise de tendências.
      </p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'StatsSummary',
  data() {
    return {
      lastUpdate: this.getCurrentTime(),
      totalMetrics: 8,
      activeAlerts: 2,
      performance: 94
    }
  },
  methods: {
    getCurrentTime() {
      return new Date().toLocaleTimeString('pt-BR', {
        hour: '2-digit',
        minute: '2-digit'
      })
    }
  },
  mounted() {
    // Atualizar o tempo a cada minuto
    setInterval(() => {
      this.lastUpdate = this.getCurrentTime()
    }, 60000)
  }
}
</script>

<style scoped>
.stats-summary {
  background: linear-gradient(135deg, rgba(17, 24, 39, 0.6) 0%, rgba(31, 41, 55, 0.4) 100%);
  backdrop-filter: blur(10px);
}
</style>
