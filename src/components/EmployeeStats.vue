<script setup>
import { computed } from 'vue'

const props = defineProps({
  employees: {
    type: Array,
    required: true
  }
})

const total = computed(() => props.employees.length)

const departements = computed(() => {
  const map = new Map()
  props.employees.forEach(emp => {
    map.set(emp.departement, (map.get(emp.departement) || 0) + 1)
  })
  return Array.from(map, ([nom, count]) => ({ nom, count }))
})
</script>

<template>
  <div class="stats">
    <h3>Statistiques</h3>
    <div class="stat-card">
      <span class="label">Total employés</span>
      <span class="value">{{ total }}</span>
    </div>
    <div class="stat-card">
      <span class="label">Par département</span>
      <ul v-if="departements.length">
        <li v-for="d in departements" :key="d.nom">{{ d.nom }} : {{ d.count }}</li>
      </ul>
      <slot></slot> <!-- slot pour message personnalisé -->
    </div>
  </div>
</template>

<style scoped>
.stats {
  color: #1c1c1e;
}
h3 {
  font-size: 1.1rem;
  margin-bottom: 16px;
}
.stat-card {
  background: #f9f9fb;
  border-radius: 12px;
  padding: 14px;
  margin-bottom: 16px;
}
.label {
  display: block;
  font-size: 0.75rem;
  text-transform: uppercase;
  color: #8e8e93;
  margin-bottom: 6px;
}
.value {
  font-size: 1.4rem;
  font-weight: 600;
}
ul {
  list-style: none;
  padding: 0;
  margin-top: 8px;
}
li {
  font-size: 0.85rem;
  padding: 2px 0;
}
</style>