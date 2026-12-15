
<script setup>
defineProps({
  maestro: {
    type: Object,
    required: true
  }
})

// Niveles de dificultad
const dificultades = {
  1: 'Fácil',
  2: 'Intermedia',
  3: 'Difícil'
}
</script>

<template>
  <section class="profesor-card">

    <h2>Profesor seleccionado</h2>

    <img
        :src="maestro.foto"
        :alt="maestro.nombre"
        class="foto-profesor"
    />

    <h3>{{ maestro.nombre }}</h3>

    <p>Dificultad del profesor:</p>

    <strong :class="'nivel-' + maestro.dificultadMaestro">
      {{ dificultades[maestro.dificultadMaestro] || 'Sin datos' }}
    </strong>

    <p>Calificación del profesor:</p>

    <div class="estrellas">
      <span
          v-for="estrella in 5"
          :key="estrella"
          :class="{ activa: estrella <= maestro.calificacion }"
      >
        ★
      </span>
    </div>

    <p>{{ maestro.calificacion }} de 5</p>

  </section>
</template>

<style scoped>
.profesor-card {
  background: #091428;
  border: 1px solid #785a28;
  border-radius: 8px;
  padding: 30px;
  max-width: 650px;
  margin: 30px auto;
  text-align: center;
  color: #f0e6d2;
}

h2, h3 {
  color: #c8aa6e;
}

.foto-profesor {
  width: 220px;
  height: 280px;
  object-fit: cover;
  border: 2px solid #c8aa6e;
  border-radius: 8px;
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

.estrellas {
  font-size: 35px;
  color: #414141;
}

.estrellas .activa {
  color: #c8aa6e;
}

p {
  margin: 15px 0;
}
</style>
