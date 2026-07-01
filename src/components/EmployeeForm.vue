<script setup>
import { reactive, watch, ref } from 'vue'

const props = defineProps({
  employee: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['save', 'cancel'])

const form = reactive({
  nom: '',
  prenom: '',
  poste: '',
  departement: '',
  salaire: ''
})

const isEditing = ref(false)

watch(() => props.employee, (emp) => {
  if (emp) {
    form.nom = emp.nom
    form.prenom = emp.prenom
    form.poste = emp.poste
    form.departement = emp.departement
    form.salaire = emp.salaire.toString()
    isEditing.value = true
  } else {
    resetForm()
  }
}, { immediate: true })

function resetForm() {
  form.nom = ''
  form.prenom = ''
  form.poste = ''
  form.departement = ''
  form.salaire = ''
  isEditing.value = false
}

function submit() {
  if (!form.nom || !form.prenom || !form.poste || !form.departement || !form.salaire) {
    alert('Tous les champs sont requis.')
    return
  }
  const salaireNum = parseFloat(form.salaire)
  if (isNaN(salaireNum)) {
    alert('Salaire invalide.')
    return
  }
  emit('save', {
    nom: form.nom,
    prenom: form.prenom,
    poste: form.poste,
    departement: form.departement,
    salaire: salaireNum
  })
  resetForm()
}

function cancel() {
  resetForm()
  emit('cancel')
}
</script>

<template>
  <div class="form-wrapper">
    <form @submit.prevent="submit" class="employee-form">
      <h3>{{ isEditing ? 'Modifier l\'employé' : 'Ajouter un employé' }}</h3>
      
      <div class="form-row">
        <div class="form-group">
          <label>Nom</label>
          <input v-model="form.nom" type="text" required placeholder="Ex: Dupont" />
        </div>
        <div class="form-group">
          <label>Prénom</label>
          <input v-model="form.prenom" type="text" required placeholder="Ex: Alice" />
        </div>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label>Poste</label>
          <input v-model="form.poste" type="text" required placeholder="Ex: Développeuse" />
        </div>
        <div class="form-group">
          <label>Département</label>
          <select v-model="form.departement" required>
            <option value=""> Sélectionner </option>
            <option>IT</option>
            <option>Création</option>
            <option>Marketing</option>
            <option>RH</option>
          </select>
        </div>
      </div>

      <div class="form-row">
        <div class="form-group salaire-group">
          <label>Salaire</label>
          <input v-model="form.salaire" type="number" min="0" step="100" required placeholder="Ex: 45000" />
        </div>
      </div>

      <div class="form-actions">
        <button type="submit" class="btn-primary">{{ isEditing ? 'Modifier' : 'Ajouter' }}</button>
        <button v-if="isEditing" type="button" @click="cancel" class="btn-secondary">Annuler</button>
      </div>
    </form>
  </div>
</template>

<style scoped>
.form-wrapper {
  margin-bottom: 24px; /* espace entre le formulaire et la liste */
}

.employee-form {
  background: #ffffff;
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.04);
  max-width: 100%;
  overflow: hidden; /* empêche les débordements */
}

.employee-form h3 {
  font-size: 1.2rem;
  font-weight: 600;
  margin-bottom: 20px;
  color: #1c1c1e;
}

.form-row {
  display: flex;
  gap: 16px;
  margin-bottom: 16px;
  flex-wrap: wrap; /* passe en colonne sur petit écran */
}

.form-group {
  flex: 1;
  min-width: 200px; /* évite que le champ soit trop étroit */
}

.salaire-group {
  max-width: 300px; /* pour ne pas étirer le champ salaire sur toute la largeur */
}

label {
  display: block;
  font-size: 0.85rem;
  font-weight: 500;
  margin-bottom: 4px;
  color: #3a3a3c;
}

input,
select {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #d1d1d6;
  border-radius: 10px;
  font-size: 0.95rem;
  background: #fafafa;
  transition: border-color 0.2s, box-shadow 0.2s;
  box-sizing: border-box;
}

input:focus,
select:focus {
  border-color: #007aff;
  box-shadow: 0 0 0 3px rgba(0, 122, 255, 0.1);
  background: #ffffff;
}

.form-actions {
  display: flex;
  gap: 10px;
  margin-top: 8px;
}

.btn-primary {
  padding: 10px 20px;
  background: #007aff;
  color: white;
  border: none;
  border-radius: 10px;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-primary:hover {
  background: #0066d6;
}

.btn-secondary {
  padding: 10px 20px;
  background: #e5e5ea;
  color: #1c1c1e;
  border: none;
  border-radius: 10px;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-secondary:hover {
  background: #d1d1d6;
}
</style>