<script setup lang="ts">
import { computed, ref } from 'vue'
import type { ChartOptions } from 'chart.js'
import { Bar, Line } from 'vue-chartjs'
import {
  Chart as ChartJS,
  BarElement,
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  ArcElement,
  Tooltip,
  Legend,
  Filler,
} from 'chart.js'
import metricsData from '../data/metrics.json'

ChartJS.register(
  BarElement,
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  ArcElement,
  Tooltip,
  Legend,
  Filler,
)

interface MetricEntry {
  month: string
  revenue: number
  visitors: number
  conversion: number
  orders: number
}

const metrics = metricsData as MetricEntry[]
const selectedMonth = ref('All')
const monthOptions = ['All', ...metrics.map((entry) => entry.month)]

const filteredMetrics = computed(() => {
  if (selectedMonth.value === 'All') {
    return metrics
  }

  return metrics.filter((entry) => entry.month === selectedMonth.value)
})

const summaryCards = computed(() => {
  const data = filteredMetrics.value
  if (selectedMonth.value === 'All') {
    return [
      {
        label: 'Revenue',
        value: `$${(data.reduce((sum, item) => sum + item.revenue, 0) / 1000).toFixed(0)}k`,
        change: '+8.4%',
        icon: 'cash-multiple',
        positive: true,
      },
      {
        label: 'Visitors',
        value: data.reduce((sum, item) => sum + item.visitors, 0).toLocaleString(),
        change: '+5.1%',
        icon: 'account-group',
        positive: true,
      },
      {
        label: 'Conversions',
        value: `${(data.reduce((sum, item) => sum + item.conversion, 0) / data.length * 100).toFixed(1)}%`,
        change: '-0.2%',
        icon: 'chart-line',
        positive: false,
      },
      {
        label: 'Orders',
        value: data.reduce((sum, item) => sum + item.orders, 0).toLocaleString(),
        change: '+3.2%',
        icon: 'shopping-outline',
        positive: true,
      },
    ]
  }

  const current = data[0]
  const previous = metrics[metrics.findIndex((item) => item.month === current.month) - 1]
  const monthDelta = previous ? ((current.revenue - previous.revenue) / previous.revenue) * 100 : 0

  return [
    {
      label: 'Revenue',
      value: `$${current.revenue.toLocaleString()}`,
      change: `${monthDelta >= 0 ? '+' : ''}${monthDelta.toFixed(1)}%`,
      icon: 'cash-multiple',
      positive: monthDelta >= 0,
    },
    {
      label: 'Visitors',
      value: current.visitors.toLocaleString(),
      change: `${current.visitors >= previous?.visitors ? '+' : ''}${previous ? (((current.visitors - previous.visitors) / previous.visitors) * 100).toFixed(1) : '0.0'}%`,
      icon: 'account-group',
      positive: current.visitors >= (previous?.visitors ?? current.visitors),
    },
    {
      label: 'Conversions',
      value: `${(current.conversion * 100).toFixed(1)}%`,
      change: `${current.conversion >= (previous?.conversion ?? current.conversion) ? '+' : ''}${previous ? (((current.conversion - previous.conversion) / previous.conversion) * 100).toFixed(1) : '0.0'}%`,
      icon: 'chart-line',
      positive: current.conversion >= (previous?.conversion ?? current.conversion),
    },
    {
      label: 'Orders',
      value: current.orders.toLocaleString(),
      change: `${current.orders >= (previous?.orders ?? current.orders) ? '+' : ''}${previous ? (((current.orders - previous.orders) / previous.orders) * 100).toFixed(1) : '0.0'}%`,
      icon: 'shopping-outline',
      positive: current.orders >= (previous?.orders ?? current.orders),
    },
  ]
})

const revenueChartData = computed(() => ({
  labels: filteredMetrics.value.map((item) => item.month.replace(' 2025', '')),
  datasets: [
    {
      label: 'Revenue',
      data: filteredMetrics.value.map((item) => item.revenue),
      backgroundColor: '#5b7cff',
      borderRadius: 8,
      maxBarThickness: 34,
    },
  ],
}))

const visitorsChartData = computed(() => ({
  labels: filteredMetrics.value.map((item) => item.month.replace(' 2025', '')),
  datasets: [
    {
      label: 'Visitors',
      data: filteredMetrics.value.map((item) => item.visitors),
      borderColor: '#42a5f5',
      backgroundColor: 'rgba(66,165,245,0.16)',
      fill: true,
      tension: 0.35,
      pointRadius: 3,
    },
  ],
}))

const conversionChartData = computed(() => ({
  labels: filteredMetrics.value.map((item) => item.month.replace(' 2025', '')),
  datasets: [
    {
      label: 'Conversion rate',
      data: filteredMetrics.value.map((item) => item.conversion * 100),
      borderColor: '#66bb6a',
      backgroundColor: 'rgba(102,187,106,0.22)',
      fill: true,
      tension: 0.35,
      pointRadius: 3,
    },
  ],
}))

const chartOptions: ChartOptions<'bar'> = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { display: false },
  },
  scales: {
    y: {
      ticks: { color: '#9ca3af' },
      grid: { color: 'rgba(255,255,255,0.06)' },
    },
    x: {
      ticks: { color: '#9ca3af' },
      grid: { display: false },
    },
  },
}

const lineChartOptions = {
  ...chartOptions,
  plugins: {
    legend: { display: false },
  },
} as ChartOptions<'line'>

const areaChartOptions = {
  ...chartOptions,
  plugins: {
    legend: { display: false },
  },
} as ChartOptions<'line'>
</script>

<template>
  <v-app class="dashboard-shell">
    <v-app-bar flat class="px-4" color="surface">
      <v-toolbar-title class="text-h6 font-weight-medium">My Dashboard</v-toolbar-title>
      <v-spacer />
      <v-select
        v-model="selectedMonth"
        :items="monthOptions"
        label="Month"
        density="comfortable"
        variant="outlined"
        hide-details
        class="month-picker"
      />
    </v-app-bar>

    <v-main>
      <v-container fluid class="py-8">
        <v-row dense>
          <v-col cols="12">
            <div class="hero-block">
              <div>
                <p class="text-caption text-indigo-accent-2 mb-2">Business overview</p>
                <h1 class="text-h4 font-weight-bold">Performance for {{ selectedMonth === 'All' ? 'the full year' : selectedMonth }}</h1>
                <p class="text-body-2 text-medium-emphasis mt-2">A clear view of revenue, traffic, conversion, and orders across the business.</p>
              </div>
              <v-chip color="indigo" prepend-icon="mdi-trending-up" variant="flat">
                {{ selectedMonth === 'All' ? 'Annual outlook' : 'Monthly snapshot' }}
              </v-chip>
            </div>
          </v-col>

          <v-col v-for="card in summaryCards" :key="card.label" cols="12" sm="6" lg="3">
            <v-card class="summary-card" rounded="xl" elevation="0">
              <v-card-text class="d-flex align-center justify-space-between">
                <div>
                  <div class="text-caption text-medium-emphasis">{{ card.label }}</div>
                  <div class="text-h5 font-weight-bold mt-2">{{ card.value }}</div>
                  <div class="d-flex align-center mt-2" :class="card.positive ? 'text-success' : 'text-error'">
                    <v-icon size="16" class="mr-1">{{ card.positive ? 'mdi-arrow-up' : 'mdi-arrow-down' }}</v-icon>
                    <span class="text-caption">{{ card.change }} vs previous</span>
                  </div>
                </div>
                <v-avatar color="indigo-darken-2" size="44">
                  <v-icon>{{ card.icon }}</v-icon>
                </v-avatar>
              </v-card-text>
            </v-card>
          </v-col>

          <v-col cols="12" md="6">
            <v-card class="chart-card" rounded="xl" elevation="0">
              <v-card-title class="px-0 pt-0">Revenue by month</v-card-title>
              <div class="chart-frame">
                <Bar :data="revenueChartData" :options="chartOptions" />
              </div>
            </v-card>
          </v-col>

          <v-col cols="12" md="6">
            <v-card class="chart-card" rounded="xl" elevation="0">
              <v-card-title class="px-0 pt-0">Visitors over time</v-card-title>
              <div class="chart-frame">
                <Line :data="visitorsChartData" :options="lineChartOptions" />
              </div>
            </v-card>
          </v-col>

          <v-col cols="12">
            <v-card class="chart-card" rounded="xl" elevation="0">
              <v-card-title class="px-0 pt-0">Conversion trend</v-card-title>
              <div class="chart-frame large">
                <Line :data="conversionChartData" :options="areaChartOptions" />
              </div>
            </v-card>
          </v-col>
        </v-row>
      </v-container>
    </v-main>
  </v-app>
</template>
