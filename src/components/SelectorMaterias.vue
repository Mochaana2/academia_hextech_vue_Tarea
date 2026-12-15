
<script setup>
// Datos recibidos desde App.vue
defineProps({
  semestres: Array,
  materias: Array,
  maestros: Array
})

// Variables vinculadas con App.vue
const semestreSeleccionado = defineModel('semestre')
const materiaSeleccionada = defineModel('materia')
const maestroSeleccionado = defineModel('maestro')

// Reiniciar las selecciones
function cambiarSemestre() {
  materiaSeleccionada.value = ''
  maestroSeleccionado.value = ''
}

function cambiarMateria() {
  maestroSeleccionado.value = ''
}
</script>

<template>
  <section class="selectores">

    <div class="selector">
      <label for="semestre">Selecciona el semestre</label>

      <select
          id="semestre"
          v-model="semestreSeleccionado"
          @change="cambiarSemestre"
      >
        <option value="">Selecciona un semestre</option>

        <option
            v-for="semestre in semestres"
            :key="semestre.numero"
            :value="semestre.numero"
        >
          {{ semestre.nombre }}
        </option>
      </select>
    </div>

    <div class="selector">
      <label for="materia">Selecciona la materia</label>

      <select
          id="materia"
          v-model="materiaSeleccionada"
          :disabled="!semestreSeleccionado"
          @change="cambiarMateria"
      >
        <option value="">Selecciona una materia</option>

        <option
            v-for="materia in materias"
            :key="materia.codigo"
            :value="materia.codigo"
        >
          {{ materia.nombre }}
        </option>
      </select>
    </div>

    <div class="selector">
      <label for="maestro">Selecciona el profesor</label>

      <select
          id="maestro"
          v-model="maestroSeleccionado"
          :disabled="!materiaSeleccionada"
      >
        <option value="">Selecciona un profesor</option>

        <option
            v-for="maestro in maestros"
            :key="maestro.nombre"
            :value="maestro.nombre"
        >
          {{ maestro.nombre }}
        </option>
      </select>
    </div>

  </section>
</template>

<style scoped>
.selectores {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 20px;
  margin: 30px auto;
}

.selector {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

label {
  color: #c8aa6e;
  font-weight: bold;
}

select {
  padding: 12px;
  background-color: #091428;
  color: #f0e6d2;
  border: 1px solid #c8aa6e;
  border-radius: 5px;
  min-width: 230px;
  max-width: 350px;
}

select:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
</style>
