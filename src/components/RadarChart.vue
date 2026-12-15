
<script setup>
import { ref, onMounted, watch, onBeforeUnmount } from 'vue'
import Chart from 'chart.js/auto'

const props = defineProps({
  stats: {
    type: Object,
    required: true
  }
})

const canvas = ref(null)
let grafica = null

// Crear la gráfica de radar
function crearGrafica() {
  if (grafica) {
    grafica.destroy()
  }

  grafica = new Chart(canvas.value, {
    type: 'radar',

    data: {
      labels: [
        'Carga de trabajo',
        'Complejidad',
        'Claridad',
        'Asistencia',
        'Exámenes'
      ],

      datasets: [{
        label: 'Dificultad de la materia',

        data: [
          props.stats.cargaTrabajo,
          props.stats.complejidad,
          props.stats.claridad,
          props.stats.asistencia,
          props.stats.examenes
        ],

        backgroundColor: 'rgba(200, 170, 110, 0.25)',
        borderColor: '#c8aa6e',
        pointBackgroundColor: '#c8aa6e',
        pointBorderColor: '#f0e6d2',
        borderWidth: 2
      }]
    },

    options: {
      responsive: true,
      maintainAspectRatio: false,

      scales: {
        r: {
          min: 0,
          max: 100,

          ticks: {
            stepSize: 20,
            color: '#a09b8c',
            backdropColor: 'transparent'
          },

          grid: {
            color: 'rgba(200, 170, 110, 0.2)'
          },

          angleLines: {
            color: 'rgba(200, 170, 110, 0.3)'
          },

          pointLabels: {
            color: '#f0e6d2',
            font: {
              size: 12
            }
          }
        }
      },

      plugins: {
        legend: {
          display: false
        }
      }
    }
  })
}

// Crear la gráfica al iniciar el componente
onMounted(crearGrafica)

// Actualizar al cambiar de materia
watch(() => props.stats, crearGrafica, {
  deep: true
})

// Eliminar la gráfica al cerrar el componente
onBeforeUnmount(() => {
  if (grafica) {
    grafica.destroy()
  }
})
</script>

<template>
  <div class="radar-container">
    <h3>Gráfica de dificultad</h3>
    <div class="grafica">
      <canvas ref="canvas"></canvas>
    </div>
  </div>
</template>

<style scoped>
.radar-container {
  margin-top: 30px;
  text-align: center;
}

h3 {
  color: #c8aa6e;
}

.grafica {
  position: relative;
  width: 100%;
  height: 350px;
}
</style>
