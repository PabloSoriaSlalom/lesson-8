<script setup lang="ts">
interface Props {
  label: string
  value: string
  change: string
  icon: string
  positive: boolean
}

defineProps<Props>()
</script>

<template>
  <v-card class="summary-card" rounded="xl" elevation="0">
    <v-card-text class="d-flex align-center justify-space-between">
      <div>
        <div class="text-caption text-medium-emphasis">{{ label }}</div>
        <div class="text-h5 font-weight-bold mt-2">{{ value }}</div>
        <div class="d-flex align-center mt-2" :class="positive ? 'text-success' : 'text-error'">
          <v-icon size="16" class="mr-1">{{ positive ? 'mdi-arrow-up' : 'mdi-arrow-down' }}</v-icon>
          <span class="text-caption">{{ change }} vs previous</span>
        </div>
      </div>
      <v-avatar color="indigo-darken-2" size="44">
        <v-icon :icon="icon" size="24" />
      </v-avatar>
    </v-card-text>
  </v-card>
</template>
