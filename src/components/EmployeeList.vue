<script setup>
defineProps({
  employees: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['edit', 'delete'])
</script>

<template>
  <div class="list-container">
    <div v-if="employees.length === 0" class="empty">Aucun employé trouvé.</div>
    <table v-else class="table">
      <thead>
        <tr>
          <th>Nom</th>
          <th>Prénom</th>
          <th>Poste</th>
          <th>Département</th>
          <th>Salaire</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="emp in employees" :key="emp.id">
          <td>{{ emp.nom }}</td>
          <td>{{ emp.prenom }}</td>
          <td>{{ emp.poste }}</td>
          <td>{{ emp.departement }}</td>
          <td>{{ emp.salaire }} €</td>
          <td class="actions-cell">
            <button @click="emit('edit', emp)" class="btn-icon">✎</button>
            <button @click="emit('delete', emp.id)" class="btn-icon delete">✕</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
.list-container {
  background: white;
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.04);
}
.table {
  width: 100%;
  border-collapse: collapse;
}
th, td {
  text-align: left;
  padding: 10px 8px;
  border-bottom: 1px solid #f0f0f5;
}
th {
  font-size: 0.75rem;
  text-transform: uppercase;
  color: #8e8e93;
}
.actions-cell {
  display: flex;
  gap: 6px;
}
.btn-icon {
  background: none;
  border: 1px solid #d1d1d6;
  border-radius: 8px;
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}
.btn-icon:hover {
  background: #f0f0f5;
}
.btn-icon.delete:hover {
  background: #ffeeed;
  border-color: #ff3b30;
  color: #ff3b30;
}
.empty {
  text-align: center;
  color: #8e8e93;
  padding: 24px;
}
</style>