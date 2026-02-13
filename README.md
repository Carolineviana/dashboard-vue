# Dashboard Vue.js Moderno

Um dashboard moderno e responsivo criado com Vue.js, inspirado em interfaces analytics contemporâneas com gráficos interativos e design minimalista.

## ✨ Características

- 🎨 **Design Moderno**: Interface elegante com gradientes e animações suaves
- 📱 **Totalmente Responsivo**: Adaptado para desktop, tablet e mobile
- 📊 **Gráficos Interativos**: Gráficos de linha e circulares animados
- 🌟 **Animações**: Efeitos de entrada e transições fluidas
- 🎯 **Performance**: Otimizado para velocidade e fluidez
- 💬 **Tooltips Informativos**: Explicações detalhadas para cada métrica
- 📈 **Análises Contextuais**: Textos explicativos com insights de negócio
- ⚡ **Tempo Real**: Atualizações automáticas e indicadores de status

## 🚀 Tecnologias Utilizadas

- **Vue.js 3** - Framework JavaScript reativo
- **Vite** - Build tool moderna e rápida
- **CSS3** - Animações e gradientes avançados
- **SVG** - Gráficos vetoriais para visualizações

## 📦 Instalação

1. **Clone o repositório**:
   ```bash
   git clone <repository-url>
   cd dashboard-vue
   ```

2. **Instale as dependências**:
   ```bash
   npm install
   ```

3. **Execute em modo desenvolvimento**:
   ```bash
   npm run dev
   ```

4. **Acesse no navegador**:
   ```
   http://localhost:3000
   ```

## 🏗️ Build para Produção

```bash
npm run build
```

## 📱 Screenshots

O dashboard inclui duas seções principais:

### Primeira Seção:
- **Hours Worked**: Gráfico de linha com métricas de horas trabalhadas (+269, +4.33%)
- **Facetalk Time**: Visualização de tempo de comunicação (76%, -2.1%)
- **IBApps Website**: Progress circular para métricas de website (76%)
- **Exxon Mobile**: Progress circular para métricas mobile (64%)

### Segunda Seção (Nova):
- **Revenue**: Gráfico de linha em laranja mostrando receita (23k)
- **Total Sales**: Gráfico de barras colorido com vendas totais ($10,643)
- **Successful Transaction**: Progress circular azul com dados detalhados (68%, 131.432/153.283)
- **Returning Customer Rate**: Progress circular laranja (82%, 30.053/26.004)
- **Sales Target Completed**: Progress circular rosa (34%, 9.872/29.015)

## 🎨 Componentes

### MetricCard
Cartão base para exibição de métricas com:
- Título e valor
- Indicadores de mudança (positivo/negativo)
- Área para gráficos

### LineChart
Gráfico de linha SVG com:
- Animações suaves de entrada
- Gradientes personalizados
- Pontos interativos

### CircularProgress
Gráfico circular de progresso com:
- Animação de preenchimento
- Múltiplas cores (cyan/purple)
- Percentual animado

### BarChart
Gráfico de barras colorido com:
- Múltiplas cores personalizáveis
- Labels dos dias da semana
- Animações escalonadas
- Grid de fundo sutil

### AdvancedCircularProgress
Gráfico circular avançado com:
- Animação de preenchimento suave
- Dados primários e secundários
- Múltiplas cores (blue/orange/pink)
- Indicadores visuais coloridos

### InfoTooltip
Componente de informações com:
- Tooltips interativos ao hover
- Explicações detalhadas das métricas
- Design não intrusivo
- Ícones informativos

### StatsSummary
Painel de resumo executivo com:
- Status do sistema em tempo real
- Métricas consolidadas
- Indicadores de performance
- Resumo contextual dos dados

## 🔧 Personalização

### Cores
Edite o arquivo `src/style.css` para customizar as cores:

```css
/* Gradientes personalizados */
.gradient-custom {
  background: linear-gradient(135deg, #your-color 0%, #your-color-2 100%);
}
```

### Dados
Modifique os dados dos gráficos no arquivo `src/App.vue`:

```javascript
data() {
  return {
    hoursWorkedData: [
      { x: 0, y: 30 },
      { x: 1, y: 45 },
      // ... seus dados
    ]
  }
}
```

## 📈 Estrutura do Projeto

```
src/
├── components/
│   ├── MetricCard.vue               # Cartão base para métricas
│   ├── LineChart.vue                # Gráfico de linha SVG
│   ├── CircularProgress.vue         # Gráfico circular simples
│   ├── BarChart.vue                # Gráfico de barras colorido
│   ├── AdvancedCircularProgress.vue # Gráfico circular com dados extras
│   ├── InfoTooltip.vue             # Tooltips informativos
│   ├── StatsSummary.vue            # Painel de resumo executivo
│   └── Icon.vue                    # Componente de ícones SVG
├── App.vue                         # Componente principal
├── main.js                         # Ponto de entrada
└── style.css                      # Estilos globais
```

## 🌟 Funcionalidades

- ✅ Layout responsivo para todos os dispositivos
- ✅ Animações suaves de entrada
- ✅ Gráficos interativos e animados
- ✅ Design moderno com gradientes
- ✅ Métricas em tempo real
- ✅ Performance otimizada
- ✅ Tooltips explicativos para cada gráfico
- ✅ Análises contextuais com insights
- ✅ Resumo executivo automático
- ✅ Indicadores de status do sistema
- ✅ Atualização automática de horário

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para detalhes.

---

Desenvolvido com ❤️ usando Vue.js
# dashboard-vue
