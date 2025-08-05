<template>
    <div class="card p-4 shadow-sm">
      <h3 class="text-center">Ajouter un Matériel(s)</h3>
      <form @submit.prevent="ajouter">
        <div class="mb-3">
          <label class="form-label">Désignation</label>
          <input v-model="materiel.design" class="form-control" placeholder="Materiels" required>
        </div>
  
        <div class="mb-3">
          <label class="form-label">État</label>
          <select v-model="materiel.etat" class="form-select">
            <option>Mauvais</option>
            <option>Bon</option>
            <option>Abimé</option>
          </select>
        </div>
  
        <div class="mb-3">
          <label class="form-label">Quantité</label>
          <input v-model.number="materiel.quantite" type="number" min="0" class="form-control" required>
        </div>
  
        <button type="submit" class="btn btn-primary w-100">Ajouter</button>
      </form>
    </div>
  </template>
  
  <script>
  export default {
    data() {
      return {
        materiel: { design: '', etat: 'Bon', quantite: 1 }
      };
    },
    methods: {
      ajouter() {
        this.$emit('materielAjoute', { ...this.materiel });
        this.materiel = { design: '', etat: 'Bon', quantite: 1 };
      }
    }
  };
  </script>
  
  <style scoped>
  .card {
    max-width: 500px;
    margin: auto;
  }
  </style>
  