<template>
  <div class="dashboard-container">
    <div class="dashboard-header">
      <img src="@/assets/logoEnderaid.jpg" alt="Logo" style="height: 8vh;" />
    </div>

    <div class="chart-grid">
      <div class="chart-card">
        <apexchart type="bar" height="300" :options="barOptions" :series="barSeries" />
      </div>

      <div class="chart-card">
        <apexchart type="line" height="300" :options="lineOptions" :series="lineSeries" />
      </div>

      <div class="chart-card">
        <apexchart type="pie" height="300" :options="pieOptions" :series="pieSeries" />
      </div>

      <div class="chart-card">
        <apexchart type="bar" height="300" :options="stackedOptions" :series="stackedSeries" />
      </div>

      <div class="chart-card">
        <apexchart type="bar" height="300" :options="rankingOptions" :series="rankingSeries" />
      </div>

      <div class="chart-card">
        <apexchart type="heatmap" height="300" :options="heatmapOptions" :series="heatmapSeries" />
      </div>

      <div class="chart-card">
        <apexchart type="radar" height="300" :options="radarOptions" :series="radarSeries" />
      </div>

      <div class="chart-card">
        <apexchart type="area" height="300" :options="areaOptions" :series="areaSeries" />
      </div>

      <div class="chart-card">
        <apexchart type="boxPlot" height="300" :options="boxOptions" :series="boxSeries" />
      </div>

      <div class="chart-card">
        <apexchart type="line" height="300" :options="compareOptions" :series="compareSeries" />
      </div>

      <div class="chart-card">
        <apexchart type="radialBar" height="300" :options="gaugeOptions" :series="gaugeSeries" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

// Dados baseados nos 10 participantes e no torneio
const participantes = ["Maurício", "Felipe", "Parrasio", "André", "Chris", "Daniel", "Rapha", "Marcos", "Priscila", "Jenni"];
const modalidades = ["Corrida", "Bike", "Caminhada"];
const semanas = ["Semana 1", "Semana 2", "Semana 3", "Semana 4", "Semana 5", "Semana 6", "Semana 7", "Semana 8"];
const equipes = ["Equipe BR", "Equipe USA", "Equipe JAP", "Equipe FRA"];
const generateUniqueColor = () => {
  const letters = '0123456789ABCDEF';
  let color = '#';
  for (let i = 0; i < 6; i++) {
    color += letters[Math.floor(Math.random() * 16)];
  }
  return color;
};

const radarSeries = ref(participantes.map(nome => ({
  name: nome,
  data: [
    Math.floor(Math.random() * 100),
    Math.floor(Math.random() * 100),
    Math.floor(Math.random() * 100)
  ]
})));

const uniqueColors = participantes.map(() => generateUniqueColor());
// Gráfico 1: Pontos Individuais
const barSeries = ref([{ name: "Pontos", data: [150, 200, 180, 90, 150, 200, 180, 90, 150, 88] }]);
const barOptions = ref({
  chart: { type: "bar" },
  xaxis: { categories: participantes },
  title: { text: "Pontos Individuais" },
});

// Gráfico 2: Evolução Diária
const lineSeries = ref([
  { name: "Maurício", data: [12, 14, 16, 15, 17, 18, 20] },
  { name: "Felipe", data: [10, 11, 13, 12, 14, 15, 16] },
  { name: "Parrasio", data: [9, 10, 11, 12, 13, 14, 15] },
  { name: "André", data: [15, 16, 17, 18, 19, 20, 21] },
  { name: "Chris", data: [13, 14, 15, 16, 17, 18, 19] },
  { name: "Daniel", data: [11, 12, 13, 14, 15, 16, 17] },
  { name: "Rapha", data: [14, 15, 16, 17, 18, 19, 20] },
  { name: "Marcos", data: [10, 12, 14, 16, 18, 20, 22] },
  { name: "Priscila", data: [9, 11, 13, 15, 17, 19, 21] },
  { name: "Jenni", data: [8, 10, 12, 14, 16, 18, 20] },
]);
const lineOptions = ref({
  chart: { type: "line" },
  xaxis: {
    categories: ["02/09", "03/09", "04/09", "05/09", "06/09", "07/09", "08/09"],
  },
  title: { text: "Evolução Diária de Pontos (1 Semana)" },
  colors: uniqueColors
});

// Gráfico 3: Distribuição por Modalidade
const pieSeries = ref([650, 500, 458]);
const pieOptions = ref({
  labels: modalidades,
  title: { text: "Distribuição Total por Modalidade" },
});

// Gráfico 4: Modalidades por Pessoa
const stackedSeries = ref([
  { name: "Corrida", data: [80, 120, 100, 60, 70, 90, 85, 90, 80, 50] },
  { name: "Bike", data: [50, 60, 70, 20, 40, 60, 50, 70, 55, 30] },
  { name: "Caminhada", data: [20, 20, 10, 10, 40, 50, 45, 20, 15, 8] },
]);
const stackedOptions = ref({
  chart: { stacked: true },
  xaxis: { categories: participantes },
  title: { text: "Contribuição por Modalidade" },
});

// Gráfico 5: Ranking de Times
const rankingSeries = ref([{ data: [1608, 1550, 1480, 1390] }]);
const rankingOptions = ref({
  chart: { type: "bar" },
  plotOptions: { bar: { horizontal: true } },
  xaxis: { categories: equipes },
  title: { text: "Ranking de Equipes" },
});

// Gráfico 6: Frequência de Atividades (Heatmap)
const heatmapSeries = ref([
  {
    name: "Atividade",
    data: Array.from({ length: 7 }, (_, i) => ({
      x: `Dia ${i + 1}`,
      y: Math.floor(Math.random() * 10) + 1,
    })),
  },
]);
const heatmapOptions = ref({
  chart: { type: "heatmap" },
  title: { text: "Frequência de Atividades" },
});

// Gráfico 7: Equilíbrio de Modalidades (Atualizado)


const radarOptions = ref({
  labels: modalidades,
  title: { text: "Equilíbrio de Modalidades" },
  colors: uniqueColors,
  markers: {
    size: 4,
  },
  tooltip: {
    y: {
      formatter: function (val) {
        return val;
      }
    }
  },
  xaxis: {
    categories: modalidades,
    labels: {
      style: {
        colors: ['#000', '#000', '#000'],
      }
    }
  }
});

// Gráfico 8: Evolução Acumulada por Modalidade
const areaSeries = ref([
  { name: "Corrida", data: [200, 450, 600, 800, 1000] },
  { name: "Bike", data: [150, 300, 450, 600, 750] },
  { name: "Caminhada", data: [100, 200, 300, 400, 500] },
]);
const areaOptions = ref({
  chart: { type: "area", stacked: true },
  xaxis: { categories: semanas },
  title: { text: "Evolução Acumulada por Modalidade" },
});

// Gráfico 9: Variação de Pontos Diários (Boxplot)
const boxSeries = ref([
  {
    type: "boxPlot",
    data: [
      { x: "Equipe BR", y: [100, 120, 150, 180, 200] },
      { x: "Equipe USA", y: [90, 110, 130, 160, 190] },
    ],
  },
]);
const boxOptions = ref({
  chart: { type: "boxPlot" },
  title: { text: "Variação de Pontos Diários (Equipe vs. Adversário)" },
});

// Gráfico 10: Comparação Head-to-Head
const compareSeries = ref([
  { name: "Equipe BR", data: [160, 350, 600, 900, 1200, 1450, 1600, 1800] },
  { name: "Equipe USA", data: [150, 300, 550, 800, 1100, 1300, 1500, 1650] },
  { name: "Equipe JAP", data: [140, 280, 500, 750, 1000, 1200, 1400, 1500] },
]);
const compareOptions = ref({
  chart: { type: "line" },
  xaxis: { categories: semanas },
  title: { text: "Comparação de Equipes (Head-to-Head)" },
});

// Gráfico 11: Progresso da Equipe (Gauge Chart)
const totalPontosEquipe = barSeries.value[0].data.reduce((acc, val) => acc + val, 0);
const metaPontos = 2000;
const porcentagem = Math.floor((totalPontosEquipe / metaPontos) * 100);

const gaugeSeries = ref([porcentagem]);
const gaugeOptions = ref({
  chart: {
    type: "radialBar",
  },
  plotOptions: {
    radialBar: {
      hollow: { size: "70%" },
      dataLabels: {
        value: {
          show: true,
          formatter: function (val) {
            return `${val}%`;
          },
        },
      },
    },
  },
  labels: ["Meta de Pontos da Equipe"],
  title: { text: "Progresso da Equipe em Relação à Meta" },
});
</script>

<style scoped>
.dashboard-container {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, "Open Sans", "Helvetica Neue", sans-serif;
  background-color: #f0f2f5;
  min-height: 100vh;
  padding: 0px 5px;
}

.dashboard-header {
  height: 10vh;
  text-align: center;
  margin-bottom: 2rem;
  display: flex;
  align-items: center;
  justify-content: end;
  padding: 5px;
  background-color: #ffffff;
  border-radius: 12px;
  padding: 0.5rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
  transition: transform 0.2s ease-in-out;
}

.chart-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.5rem;
}

.chart-card {
  background-color: #ffffff;
  border-radius: 12px;
  padding: 0.5rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
  transition: transform 0.2s ease-in-out;
}

.chart-card:hover {
  transform: translateY(-5px);
}

@media (max-width: 768px) {
  .chart-grid {
    grid-template-columns: 1fr;
  }
}
</style>