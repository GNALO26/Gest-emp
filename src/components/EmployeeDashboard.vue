<script setup>
import { ref, computed } from 'vue'
import EmployeeStats from './EmployeeStats.vue'
import EmployeeForm from './EmployeeForm.vue'
import EmployeeList from './EmployeeList.vue'

const employees = ref([
  { id: 1, nom: 'Dupont', prenom: 'Alice', poste: 'Développeuse', departement: 'IT', salaire: 45000 },
  { id: 2, nom: 'Martin', prenom: 'Bob', poste: 'Designer', departement: 'Création', salaire: 38000 },
  { id: 3, nom: 'Durand', prenom: 'Claire', poste: 'Chef de projet', departement: 'IT', salaire: 52000 }
])
let nextId = 4

const searchQuery = ref('')
const editingEmployee = ref(null)

const filteredEmployees = computed(() => {
  const q = searchQuery.value.toLowerCase().trim()
  if (!q) return employees.value
  return employees.value.filter(emp =>
    emp.nom.toLowerCase().includes(q) ||
    emp.prenom.toLowerCase().includes(q) ||
    emp.poste.toLowerCase().includes(q) ||
    emp.departement.toLowerCase().includes(q)
  )
})

function handleSave(employeeData) {
  if (editingEmployee.value) {
    const index = employees.value.findIndex(e => e.id === editingEmployee.value.id)
    if (index !== -1) employees.value[index] = { ...employeeData, id: editingEmployee.value.id }
  } else {
    employees.value.push({ ...employeeData, id: nextId++ })
  }
  editingEmployee.value = null
}

function handleEdit(employee) {
  editingEmployee.value = { ...employee }
}

function handleDelete(id) {
  employees.value = employees.value.filter(e => e.id !== id)
  if (editingEmployee.value && editingEmployee.value.id === id) editingEmployee.value = null
}

function cancelEdit() {
  editingEmployee.value = null
}
</script>

<template>
  <div class="dashboard">
    <!-- Sidebar fixe -->
    <aside class="sidebar">
      <EmployeeStats :employees="employees">
        <p v-if="employees.length === 0" class="alert-slot">Aucun employé pour le moment.</p>
      </EmployeeStats>
    </aside>

    <!-- Contenu principal (décalé à droite de la sidebar) -->
    <main class="main">
      <h2>Gestion des employés</h2>

      <EmployeeForm
        :employee="editingEmployee"
        @save="handleSave"
        @cancel="cancelEdit"
      />

      <div class="search-bar">
        <input
          v-model="searchQuery"
          type="text"
          placeholder="Rechercher un employé..."
        />
      </div>

      <EmployeeList
        :employees="filteredEmployees"
        @edit="handleEdit"
        @delete="handleDelete"
      />
    </main>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.dashboard {
  display: flex;
  min-height: 100vh;
  font-family: 'Inter', sans-serif;
  background: #f5f5f7;
  color: #1c1c1e;
}

/* Sidebar fixe */
.sidebar {
  position: fixed;
  top: 0;
  left: 0;
  width: 260px;
  height: 100vh;
  background: #ffffff;
  padding: 24px;
  border-right: 1px solid #e5e5ea;
  box-shadow: 2px 0 8px rgba(0, 0, 0, 0.02);
  overflow-y: auto;
  z-index: 10;
}

/* Contenu principal avec marge à gauche pour la sidebar */
.main {
  flex: 1;
  margin-left: 260px; /* même largeur que la sidebar */
  padding: 32px;
  overflow-y: auto;
  background: #f5f5f7;
}

h2 {
  margin-top: 0;
  margin-bottom: 24px;
}

.search-bar {
  margin-bottom: 20px;
}

.search-bar input {
  width: 100%;
  padding: 10px 14px;
  border: 1px solid #d1d1d6;
  border-radius: 12px;
  font-size: 0.95rem;
  background: white;
}

.alert-slot {
  color: #8e8e93;
  font-size: 0.9rem;
  margin-top: 8px;
}
</style>