<template>
  <div class="container mt-5">
    <h1 class="text-center mb-4">📦 Gestion des Matériels</h1>
    <AddMateriel @materielAjoute="ajouterMateriel" />
    <MaterielTable 
      :materiels="materiels" 
      @supprimer="supprimerMateriel" 
      @modifier="modifierMateriel" 
    />
    <MaterielStats :materiels="materiels" />
  </div>
</template>

<script>
import AddMateriel from './components/AddMateriel.vue';
import MaterielTable from './components/MaterielTable.vue';
import MaterielStats from './components/MaterielStats.vue';
import axios from 'axios';

export default {
  components: { AddMateriel, MaterielTable, MaterielStats },
  data() {
    return {
      materiels: []  // Liste des matériels
    };
  },
  mounted() {
    this.chargerMateriels();
  },
  methods: {
    // Charger les matériels depuis l'API au démarrage
    chargerMateriels() {
      axios.get("http://localhost:3000/api/materiels")
        .then(response => {
          this.materiels = response.data;
        })
        .catch(error => {
          console.error("Erreur lors du chargement des matériels: ", error);
        });
    },

    // Ajouter un matériel
    ajouterMateriel(nouveauMateriel) {
      axios.post("http://localhost:3000/api/materiels", nouveauMateriel)
        .then(response => {
          this.materiels.push(response.data); // Ajouter à la liste après ajout réussi
        })
        .catch(error => {
          console.error("Erreur lors de l'ajout du matériel: ", error);
        });
    },

    // Supprimer un matériel
    supprimerMateriel(index) {
      const materielToDelete = this.materiels[index];
      axios.delete(`http://localhost:3000/api/materiels/${materielToDelete.num_materiel}`)
        .then(() => {
          this.materiels.splice(index, 1); // Suppression du matériel
        })
        .catch(error => {
          console.error("Erreur lors de la suppression du matériel: ", error);
        });
    },

    // Modifier un matériel
    modifierMateriel({ index, materiel }) {
      axios.put(`http://localhost:3000/api/materiels/${materiel.num_materiel}`, materiel)
        .then(() => {
          // Mise à jour dans le tableau après modification réussie
          this.materiels.splice(index, 1, materiel);
        })
        .catch(error => {
          console.error("Erreur lors de la modification du matériel: ", error);
        });
    }
  }
};
</script>
