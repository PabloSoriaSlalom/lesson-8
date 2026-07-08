<script setup lang="ts">
interface ProgressItem {
  name: string
  value?: number | string
  percent: number
  color: string
}

interface Props {
  title: string
  items: ProgressItem[]
}

defineProps<Props>()
</script>

<template>
  <v-card class="chart-card" rounded="xl" elevation="0">
    <v-card-title class="px-6 pt-6 pb-4">{{ title }}</v-card-title>
    <div class="px-6 pb-6">
      <div v-for="item in items" :key="item.name" class="mb-4">
        <div class="d-flex justify-space-between mb-1">
          <span class="text-body-2">{{ item.name }}</span>
          <span class="text-caption text-medium-emphasis">{{ item.value }}{{ typeof item.value === 'number' ? '%' : '' }}</span>
        </div>
        <v-progress-linear :model-value="item.percent" :color="item.color" height="8" rounded />
      </div>
    </div>
  </v-card>
</template>
