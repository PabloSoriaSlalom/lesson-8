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
import MetricCard from '../components/MetricCard.vue'
import ProgressListCard from '../components/ProgressListCard.vue'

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
  shipments: number
  onTimeDeliveryRate: number
  regionalVolume: {
    northAmerica: number
    europe: number
    asia: number
  }
  openExceptions: number
  averageTransitTime: number
  capacityUtilization: number
}

const metrics = metricsData as MetricEntry[]
const selectedMonth = ref('All')
const monthOptions = ['All', ...metrics.map((entry) => entry.month)]

const formatPercent = (value: number) => `${(value * 100).toFixed(1)}%`
const formatDelta = (current: number, previous: number | null) => {
  if (previous === null || previous === 0) {
    return '+0.0%'
  }

  const delta = ((current - previous) / previous) * 100
  return `${delta >= 0 ? '+' : ''}${delta.toFixed(1)}%`
}

const filteredMetrics = computed(() => {
  if (selectedMonth.value === 'All') {
    return metrics
  }

  return metrics.filter((entry) => entry.month === selectedMonth.value)
})

const summaryCards = computed(() => {
  const data = filteredMetrics.value
  if (selectedMonth.value === 'All') {
    const lastMonth = data[data.length - 1]
    const previousMonth = data[data.length - 2]

    return [
      {
        label: 'Shipments',
        value: `${(data.reduce((sum, item) => sum + item.shipments, 0) / 1000).toFixed(0)}k`,
        change: formatDelta(lastMonth.shipments, previousMonth?.shipments ?? null),
        icon: 'mdi-truck-fast',
        positive: lastMonth.shipments >= (previousMonth?.shipments ?? lastMonth.shipments),
      },
      {
        label: 'On-time delivery',
        value: formatPercent(data.reduce((sum, item) => sum + item.onTimeDeliveryRate, 0) / data.length),
        change: formatDelta(lastMonth.onTimeDeliveryRate, previousMonth?.onTimeDeliveryRate ?? null),
        icon: 'mdi-clock-check-outline',
        positive: lastMonth.onTimeDeliveryRate >= (previousMonth?.onTimeDeliveryRate ?? lastMonth.onTimeDeliveryRate),
      },
      {
        label: 'Open exceptions',
        value: data.reduce((sum, item) => sum + item.openExceptions, 0).toLocaleString(),
        change: formatDelta(lastMonth.openExceptions, previousMonth?.openExceptions ?? null),
        icon: 'mdi-alert-circle-outline',
        positive: lastMonth.openExceptions <= (previousMonth?.openExceptions ?? lastMonth.openExceptions),
      },
      {
        label: 'Capacity',
        value: formatPercent(data.reduce((sum, item) => sum + item.capacityUtilization, 0) / data.length),
        change: formatDelta(lastMonth.capacityUtilization, previousMonth?.capacityUtilization ?? null),
        icon: 'mdi-warehouse',
        positive: lastMonth.capacityUtilization >= (previousMonth?.capacityUtilization ?? lastMonth.capacityUtilization),
      },
    ]
  }

  const current = data[0]
  const previous = metrics[metrics.findIndex((item) => item.month === current.month) - 1]

  return [
    {
      label: 'Shipments',
      value: current.shipments.toLocaleString(),
      change: formatDelta(current.shipments, previous?.shipments ?? null),
      icon: 'mdi-truck-fast',
      positive: current.shipments >= (previous?.shipments ?? current.shipments),
    },
    {
      label: 'On-time delivery',
      value: formatPercent(current.onTimeDeliveryRate),
      change: formatDelta(current.onTimeDeliveryRate, previous?.onTimeDeliveryRate ?? null),
      icon: 'mdi-clock-check-outline',
      positive: current.onTimeDeliveryRate >= (previous?.onTimeDeliveryRate ?? current.onTimeDeliveryRate),
    },
    {
      label: 'Open exceptions',
      value: current.openExceptions.toLocaleString(),
      change: formatDelta(current.openExceptions, previous?.openExceptions ?? null),
      icon: 'mdi-alert-circle-outline',
      positive: current.openExceptions <= (previous?.openExceptions ?? current.openExceptions),
    },
    {
      label: 'Capacity',
      value: formatPercent(current.capacityUtilization),
      change: formatDelta(current.capacityUtilization, previous?.capacityUtilization ?? null),
      icon: 'mdi-warehouse',
      positive: current.capacityUtilization >= (previous?.capacityUtilization ?? current.capacityUtilization),
    },
  ]
})

const shipmentsChartData = computed(() => ({
  labels: filteredMetrics.value.map((item) => item.month.replace(' 2025', '')),
  datasets: [
    {
      label: 'Shipments',
      data: filteredMetrics.value.map((item) => item.shipments),
      backgroundColor: '#5b7cff',
      borderRadius: 8,
      maxBarThickness: 34,
    },
  ],
}))

const deliveryChartData = computed(() => ({
  labels: filteredMetrics.value.map((item) => item.month.replace(' 2025', '')),
  datasets: [
    {
      label: 'On-time delivery',
      data: filteredMetrics.value.map((item) => item.onTimeDeliveryRate * 100),
      borderColor: '#42a5f5',
      backgroundColor: 'rgba(66,165,245,0.16)',
      fill: true,
      tension: 0.35,
      pointRadius: 3,
    },
  ],
}))

const exceptionsChartData = computed(() => ({
  labels: filteredMetrics.value.map((item) => item.month.replace(' 2025', '')),
  datasets: [
    {
      label: 'Open exceptions',
      data: filteredMetrics.value.map((item) => item.openExceptions),
      borderColor: '#f59e0b',
      backgroundColor: 'rgba(245,158,11,0.18)',
      fill: true,
      tension: 0.35,
      pointRadius: 3,
    },
  ],
}))

const regionalPerformance = computed(() => {
  const data = filteredMetrics.value
  const totals = data.reduce(
    (acc, item) => {
      acc.northAmerica += item.regionalVolume.northAmerica
      acc.europe += item.regionalVolume.europe
      acc.asia += item.regionalVolume.asia
      return acc
    },
    { northAmerica: 0, europe: 0, asia: 0 },
  )

  const total = Object.values(totals).reduce((sum, value) => sum + value, 0)

  return [
    { name: 'North America', value: totals.northAmerica, percent: Math.round((totals.northAmerica / total) * 100), color: 'indigo' },
    { name: 'Europe', value: totals.europe, percent: Math.round((totals.europe / total) * 100), color: 'blue' },
    { name: 'Asia', value: totals.asia, percent: Math.round((totals.asia / total) * 100), color: 'cyan' },
  ]
})

const topExceptions = computed(() => {
  const data = filteredMetrics.value
  const averageExceptions = data.reduce((sum, item) => sum + item.openExceptions, 0) / data.length

  return [
    { label: 'Customs holds', count: Math.max(6, Math.round(averageExceptions * 0.28)), severity: 'High' },
    { label: 'Weather delays', count: Math.max(4, Math.round(averageExceptions * 0.22)), severity: 'Medium' },
    { label: 'Equipment issues', count: Math.max(3, Math.round(averageExceptions * 0.18)), severity: 'Medium' },
  ]
})

const modeMix = computed(() => [
  { name: 'Road', value: 58, percent: 58, color: 'indigo' },
  { name: 'Air', value: 24, percent: 24, color: 'blue' },
  { name: 'Ocean', value: 18, percent: 18, color: 'teal' },
])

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
    <v-app-bar flat class="px-4" color="surface" height="76">
      <v-toolbar-title class="d-flex align-center">
        <v-avatar color="indigo-darken-2" size="40" class="mr-3">
          <v-icon icon="mdi-truck-fast" />
        </v-avatar>
        <span class="text-subtitle-1 font-weight-bold">FastForward Logistics</span>
      </v-toolbar-title>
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
                <p class="text-caption text-indigo-accent-2 mb-2">Operations overview</p>
                <h1 class="text-h4 font-weight-bold">Performance for {{ selectedMonth === 'All' ? 'all months' : selectedMonth }}</h1>
                <p class="text-body-2 text-medium-emphasis mt-2">
                  {{ selectedMonth === 'All' ? 'A full-year view of shipment volume, delivery performance, exceptions, and network capacity.' : 'A focused monthly snapshot with change versus the previous month.' }}
                </p>
              </div>
              <v-chip color="indigo" prepend-icon="mdi-trending-up" variant="flat">
                {{ selectedMonth === 'All' ? 'Annual outlook' : 'Monthly snapshot' }}
              </v-chip>
            </div>
          </v-col>

          <v-col v-for="card in summaryCards" :key="card.label" cols="12" sm="6" lg="3">
            <MetricCard
              :label="card.label"
              :value="card.value"
              :change="card.change"
              :icon="card.icon"
              :positive="card.positive"
            />
          </v-col>

          <v-col cols="12" lg="4">
            <ProgressListCard title="Regional performance" :items="regionalPerformance" />
          </v-col>

          <v-col cols="12" lg="4">
            <v-card class="chart-card" rounded="xl" elevation="0">
              <v-card-title class="px-6 pt-6 pb-4">Top exceptions</v-card-title>
              <div class="px-6 pb-6">
                <div v-for="item in topExceptions" :key="item.label" class="d-flex justify-space-between align-center py-2">
                  <div>
                    <div class="text-body-2 font-weight-medium">{{ item.label }}</div>
                    <div class="text-caption text-medium-emphasis">{{ item.severity }} priority</div>
                  </div>
                  <v-chip size="small" color="amber-darken-2" variant="flat">{{ item.count }}</v-chip>
                </div>
              </div>
            </v-card>
          </v-col>

          <v-col cols="12" lg="4">
            <ProgressListCard title="Mode mix" :items="modeMix" />
          </v-col>

          <v-col cols="12" md="6">
            <v-card class="chart-card" rounded="xl" elevation="0">
              <v-card-title class="px-0 pt-0">Shipments by month</v-card-title>
              <div class="chart-frame">
                <Bar :data="shipmentsChartData" :options="chartOptions" />
              </div>
            </v-card>
          </v-col>

          <v-col cols="12" md="6">
            <v-card class="chart-card" rounded="xl" elevation="0">
              <v-card-title class="px-0 pt-0">On-time delivery trend</v-card-title>
              <div class="chart-frame">
                <Line :data="deliveryChartData" :options="lineChartOptions" />
              </div>
            </v-card>
          </v-col>

          <v-col cols="12">
            <v-card class="chart-card" rounded="xl" elevation="0">
              <v-card-title class="px-0 pt-0">Open exceptions trend</v-card-title>
              <div class="chart-frame large">
                <Line :data="exceptionsChartData" :options="areaChartOptions" />
              </div>
            </v-card>
          </v-col>
        </v-row>
      </v-container>
    </v-main>
  </v-app>
</template>
