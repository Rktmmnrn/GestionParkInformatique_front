<template>
    <div class="container">
      <!-- Liste des matériels -->
      <div class="table-responsive mt-4">
        <table class="table table-bordered table-striped text-center">
          <thead class="table-dark">
            <tr>
              <th>Désignation</th>
              <th>État</th>
              <th>Quantité</th>
              <th>Actions</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(materiel, index) in materiels" :key="materiel.id">
              <td v-if="editingIndex !== index">{{ materiel.design }}</td>
              <td v-else>
                <input v-model="editingMateriel.design" class="form-control" />
              </td>
  
              <td v-if="editingIndex !== index">
                <span :class="getBadgeClass(materiel.etat)">{{ materiel.etat }}</span>
              </td>
              <td v-else>
                <select v-model="editingMateriel.etat" class="form-select">
                  <option>Bon</option>
                  <option>Mauvais</option>
                  <option>Abimé</option>
                </select>
              </td>
  
              <td v-if="editingIndex !== index">{{ materiel.quantite }}</td>
              <td v-else>
                <input v-model.number="editingMateriel.quantite" type="number" min="0" class="form-control" />
              </td>
  
              <td>
                <button v-if="editingIndex !== index" @click="modifierMateriel(index)" class="btn btn-warning btn-sm me-2">Modifier</button>
                <button v-if="editingIndex === index" @click="annulerModification" class="btn btn-secondary btn-sm me-2">Annuler</button>
                <button v-if="editingIndex === index" @click="enregistrerModification" class="btn btn-success btn-sm">Enregistrer</button>
                <button v-if="editingIndex !== index" @click="deleteMateriel(index)" class="btn btn-danger btn-sm">Supprimer</button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
  
      <!-- Message de succès -->
      <div v-if="successMessage" class="alert alert-success mt-3">
        {{ successMessage }}
      </div>
    </div>
  </template>
  
  <script>
  import api from '../services/api';
  
  export default {
    props: ['materiels'],
    data() {
      return {
        editingIndex: null,
        editingMateriel: null,
        successMessage: ''
      };
    },
    // watch: {
    //   materiels: {
    //     immediate: true,
    //     handler(newMateriels) {
    //       this.localMateriels = [...newMateriels];
    //     }
    //   }
    // },
    methods: {
      // async fetchMateriels() {
      //   try {
      //     const response = await api.get('/'); // Appel à l'API
      //     this.localMateriels = response.data; // Charger les données dans le composant
      //   } catch (error) {
      //     console.error('Erreur lors du chargement des matériels :', error);
      //   }
      // },
  
      // async ajouterMateriel(nouveauMateriel) {
      //   try {
      //     const response = await api.post('/materiels', nouveauMateriel); // Appel à l'API
      //     this.localMateriels.push(response.data); // Ajouter le matériel à la liste locale
      //     this.successMessage = 'Matériel ajouté avec succès';
      //     setTimeout(() => (this.successMessage = ''), 3000);
      //   } catch (error) {
      //     console.error('Erreur lors de l\'ajout du matériel :', error);
      //   }
      // },
  
      getBadgeClass(etat) {
        return {
          'badge bg-success': etat === 'Bon',
          'badge bg-danger': etat === 'Mauvais',
          'badge bg-warning text-dark': etat === 'Abimé'
        };
      },
  
      // Suppression du matériel
      deleteMateriel(index) {
        this.$emit('supprimer', index); // Notification vers App.vue
      },
  
      // Modifier un matériel
      modifierMateriel(index) {
        this.editingIndex = index;
        this.editingMateriel = { ...this.materiels[index] }; // Créer une copie du matériel
      },
  
      // Annuler la modification
      annulerModification() {
        this.editingIndex = null;
        this.editingMateriel = null;
        console.log("annulation...");
      },
  
      // Enregistrer la modification
      enregistrerModification() {
        if (!this.editingMateriel || this.editingMateriel.quantite < 0) {
          alert("La quantité ne peut pas être négative !");
          console.log("quantité negative!!!")
          return;
        }
  
        const updatedMateriel = { ...this.editingMateriel };
        this.$emit('modifier', { index: this.editingIndex, materiel: updatedMateriel }); // Notifier App.vue
        this.successMessage = 'Matériel modifié avec succès';
        setTimeout(() => this.successMessage = '', 3000); // Réinitialiser le message après 3s
  
        // Réinitialiser les champs
        this.editingIndex = null;
        this.editingMateriel = null;
      },
  
    },

  };
  </script>
  