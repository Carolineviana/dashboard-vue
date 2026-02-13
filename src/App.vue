<template>
  <div class="min-h-screen bg-gray-900 p-4 md:p-8">
    <!-- Header -->
    <header class="mb-8 animate-fade-in-up">
      <div class="max-w-7xl mx-auto">
        <h1 class="text-4xl md:text-5xl font-bold text-white mb-2">
          Dashboard
          <span class="bg-gradient-to-r from-cyan-400 to-blue-500 bg-clip-text text-transparent">
            Analytics
          </span>
        </h1>
        <p class="text-gray-400 text-lg">Acompanhe suas métricas em tempo real</p>
      </div>
    </header>

    <!-- Stats Summary -->
    <div class="max-w-7xl mx-auto animate-fade-in-up" style="animation-delay: 0.05s">
      <StatsSummary />
    </div>

    <!-- Dashboard Grid -->
    <div class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
      <!-- Hours Worked Card -->
      <div class="lg:col-span-2 animate-fade-in-up" style="animation-delay: 0.1s">
        <MetricCard
          title="Hours worked"
          :value="269"
          prefix="+"
          :change="4.3"
          changeText="+4.33%"
          color="cyan"
          description="Total de horas trabalhadas pela equipe durante o período atual, comparado ao mês anterior."
          explanation="Aumento significativo na produtividade da equipe. O crescimento de 4.33% indica maior engajamento e eficiência nos processos."
        >
          <LineChart :data="hoursWorkedData" color="cyan" />
        </MetricCard>
      </div>

      <!-- Facetalk Time Card -->
      <div class="lg:col-span-2 animate-fade-in-up" style="animation-delay: 0.2s">
        <MetricCard
          title="Facetalk Time"
          :value="76"
          suffix="%"
          :change="-2.1"
          changeText="-2.1%"
          color="purple"
          description="Percentual de tempo gasto em comunicação direta e reuniões durante o expediente."
          explanation="Redução no tempo de reuniões pode indicar maior foco no trabalho produtivo ou melhor organização das comunicações."
        >
          <LineChart :data="facetalkData" color="purple" />
        </MetricCard>
      </div>

      <!-- IBApps Website Card -->
      <div class="lg:col-span-2 animate-fade-in-up" style="animation-delay: 0.3s">
        <MetricCard
          title="IBApps Website"
          :value="76"
          suffix="%"
          color="cyan"
          description="Taxa de performance e engajamento do website IBApps, baseada em métricas de usuário."
          explanation="Boa performance geral do website com 76% de satisfação dos usuários e tempo de carregamento otimizado."
        >
          <CircularProgress :percentage="76" color="cyan" />
        </MetricCard>
      </div>

      <!-- Exxon Mobile Card -->
      <div class="lg:col-span-2 animate-fade-in-up" style="animation-delay: 0.4s">
        <MetricCard
          title="Exxon Mobile"
          :value="64"
          suffix="%"
          color="purple"
          description="Performance e usabilidade do aplicativo mobile Exxon, incluindo crashes e reviews."
          explanation="Aplicativo mobile com performance moderada. Há margem para melhorias na experiência do usuário e estabilidade."
        >
          <CircularProgress :percentage="64" color="purple" />
        </MetricCard>
      </div>
    </div>

    <!-- Segunda seção do dashboard -->
    <div class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-6 mt-8">
      <!-- Revenue Card -->
      <div class="lg:col-span-2 animate-fade-in-up" style="animation-delay: 0.5s">
        <MetricCard
          title="Revenue"
          :value="23"
          suffix="k"
          color="orange"
          description="Receita total gerada no período atual, mostrando tendência de crescimento mensal."
          explanation="Receita de $23k demonstra crescimento consistente. O gráfico mostra picos nos finais de semana, indicando maior atividade comercial."
        >
          <LineChart :data="revenueData" color="orange" />
        </MetricCard>
      </div>

      <!-- Total Sales Card -->
      <div class="lg:col-span-3 animate-fade-in-up" style="animation-delay: 0.6s">
        <MetricCard
          title="Total sales"
          value="$10,643"
          color="multi"
          description="Vendas totais distribuídas por dia da semana, mostrando padrões de comportamento do consumidor."
          explanation="Sexta-feira apresenta o maior volume de vendas ($95), seguido por terça-feira. Segunda-feira tem menor performance de vendas."
        >
          <BarChart :data="salesData" />
        </MetricCard>
      </div>

      <!-- Successful Transaction -->
      <div class="animate-fade-in-up" style="animation-delay: 0.7s">
        <MetricCard
          title="Successful transaction"
          :value="68"
          suffix="%"
          color="blue"
          description="Taxa de transações bem-sucedidas versus tentativas totais de transação na plataforma."
          explanation="68% de sucesso indica boa estabilidade do sistema de pagamento, mas há espaço para melhorias na conversão."
        >
          <AdvancedCircularProgress 
            :percentage="68" 
            color="blue" 
            :primaryValue="131432"
            :secondaryValue="153283"
          />
        </MetricCard>
      </div>

      <!-- Returning Customer Rate -->
      <div class="animate-fade-in-up" style="animation-delay: 0.8s">
        <MetricCard
          title="Returning customer rate"
          :value="82"
          suffix="%"
          color="orange"
          description="Percentual de clientes que retornam para realizar novas compras, indicador de fidelização."
          explanation="Excelente taxa de retenção de 82%. Clientes satisfeitos estão retornando, demonstrando qualidade do produto/serviço."
        >
          <AdvancedCircularProgress 
            :percentage="82" 
            color="orange" 
            :primaryValue="30053"
            :secondaryValue="26004"
          />
        </MetricCard>
      </div>

      <!-- Sales Target Completed -->
      <div class="animate-fade-in-up" style="animation-delay: 0.9s">
        <MetricCard
          title="Sales Target Completed"
          :value="34"
          suffix="%"
          color="pink"
          description="Progresso atual em relação à meta de vendas estabelecida para o período."
          explanation="34% da meta alcançada. Ritmo atual indica necessidade de estratégias adicionais para atingir objetivo mensal."
        >
          <AdvancedCircularProgress 
            :percentage="34" 
            color="pink" 
            :primaryValue="9872"
            :secondaryValue="29015"
          />
        </MetricCard>
      </div>
    </div>
  </div>
</template>

<script>
import MetricCard from './components/MetricCard.vue'
import LineChart from './components/LineChart.vue'
import CircularProgress from './components/CircularProgress.vue'
import BarChart from './components/BarChart.vue'
import AdvancedCircularProgress from './components/AdvancedCircularProgress.vue'
import StatsSummary from './components/StatsSummary.vue'

export default {
  name: 'App',
  components: {
    MetricCard,
    LineChart,
    CircularProgress,
    BarChart,
    AdvancedCircularProgress,
    StatsSummary
  },
  data() {
    return {
      hoursWorkedData: [
        { x: 0, y: 30 },
        { x: 1, y: 45 },
        { x: 2, y: 35 },
        { x: 3, y: 60 },
        { x: 4, y: 45 },
        { x: 5, y: 80 },
        { x: 6, y: 65 }
      ],
      facetalkData: [
        { x: 0, y: 20 },
        { x: 1, y: 40 },
        { x: 2, y: 65 },
        { x: 3, y: 45 },
        { x: 4, y: 70 },
        { x: 5, y: 55 },
        { x: 6, y: 80 }
      ],
      revenueData: [
        { x: 0, y: 25 },
        { x: 1, y: 40 },
        { x: 2, y: 35 },
        { x: 3, y: 65 },
        { x: 4, y: 45 },
        { x: 5, y: 50 },
        { x: 6, y: 70 }
      ],
      salesData: [40, 65, 45, 55, 75, 95, 60]
    }
  }
}
</script>
