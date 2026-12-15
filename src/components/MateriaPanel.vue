
<script setup>
import RadarChart from './RadarChart.vue'

defineProps({
  materia: {
    type: Object,
    required: true
  }
})

// Nombres de las estadísticas
const nombreStats = {
  cargaTrabajo: 'Carga de trabajo',
  complejidad: 'Complejidad',
  claridad: 'Claridad',
  asistencia: 'Asistencia',
  examenes: 'Exámenes'
}

// Niveles de dificultad
const dificultades = {
  1: 'Fácil',
  2: 'Intermedia',
  3: 'Difícil'
}
</script>

<template>
  <section class="materia-panel">

    <h2>{{ materia.nombre }}</h2>

    <p class="codigo">
      Código: {{ materia.codigo }}
    </p>

    <div class="dificultad">
      <span>Dificultad de la materia:</span>

      <strong :class="'nivel-' + materia.dificultadMateria">
        {{ dificultades[materia.dificultadMateria] }}
      </strong>
    </div>

    <h3>Estadísticas de la materia</h3>

    <div
        v-for="(valor, clave) in materia.stats"
        :key="clave"
        class="estadistica"
    >
      <div class="stat-info">
        <span>{{ nombreStats[clave] }}</span>
        <span>{{ valor }}%</span>
      </div>

      <div class="barra">
        <div
            class="barra-progreso"
            :style="{ width: valor + '%' }"
        ></div>
      </div>
    </div>

    <RadarChart :stats="materia.stats" />

  </section>
</template>

<style scoped>
.materia-panel {
  background: #091428;
  border: 1px solid #785a28;
  border-radius: 8px;
  padding: 30px;
  max-width: 650px;
  margin: 30px auto;
  text-align: left;
  color: #f0e6d2;
}

h2 {
  color: #c8aa6e;
  margin-bottom: 10px;
}

h3 {
  color: #c8aa6e;
  margin-top: 25px;
}

.codigo {
  color: #a09b8c;
}

.dificultad {
  display: flex;
  gap: 15px;
  align-items: center;
  margin: 20px 0;
}

.nivel-1 {
  color: #2ecc71;
}

.nivel-2 {
  color: #f1c40f;
}

.nivel-3 {
  color: #e74c3c;
}

.estadistica {
  margin: 18px 0;
}

.stat-info {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
}

.barra {
  height: 12px;
  background: #1e2328;
  border-radius: 5px;
  overflow: hidden;
}

.barra-progreso {
  height: 100%;
  background: linear-gradient(90deg, #785a28, #c8aa6e);
  border-radius: 5px;
  transition: width 0.5s ease;
}
</style>
