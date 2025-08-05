<template>
    <div class="card p-4 shadow-sm">
      <h3 class="text-center">Statistiques</h3>
      <canvas ref="chart"></canvas>
    </div>
  </template>
  
  <script>
  import Chart from 'chart.js/auto';
  
  export default {
    props: ['materiels'],
    data() {
      return {
        chartInstance: null
      };
    },
    mounted() {
      this.dessinerGraphique();
    },
    watch: {
      materiels: {
        handler() {
          this.dessinerGraphique();
        },
        deep: true
      }
    },
    methods: {
      dessinerGraphique() {
        if (this.chartInstance) {
          this.chartInstance.destroy();
        }
        
        const ctx = this.$refs.chart.getContext('2d');
        const etats = { Bon: 0, Mauvais: 0, Abimé: 0 };
        
        this.materiels.forEach(m => etats[m.etat]++);
  
        this.chartInstance = new Chart(ctx, {
          type: 'pie',
          data: {
            labels: ['Bon', 'Mauvais', 'Abimé'],
            datasets: [{
              data: Object.values(etats),
              backgroundColor: ['green', 'red', 'orange']
            }]
          }
        });
      }
    }
  };
  </script>
