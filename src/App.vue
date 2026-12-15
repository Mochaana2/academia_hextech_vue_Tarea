
<script setup>
import { ref, computed, onMounted } from 'vue'
import SelectorMaterias from './components/SelectorMaterias.vue'
import MateriaPanel from './components/MateriaPanel.vue'
import ProfesorCard from './components/ProfesorCard.vue'

// Variables reactivas
const datosCompletos = ref(null)
const semestreSeleccionado = ref('')
const materiaSeleccionada = ref('')
const maestroSeleccionado = ref('')

// Cargar los datos del JSON
onMounted(async () => {
  try {
    const respuesta = await fetch('/data/materias.json')

    if (!respuesta.ok) {
      throw new Error('No se pudo cargar el JSON')
    }

    datosCompletos.value = await respuesta.json()
  } catch (error) {
    console.error('Error al cargar los datos:', error)
  }
})

// Obtener los semestres
const semestres = computed(() => {
  return datosCompletos.value?.semestres || []
})

// Obtener las materias
const materias = computed(() => {
  const semestre = semestres.value.find(
      s => s.numero === semestreSeleccionado.value
  )

  return semestre?.materias || []
})

// Obtener la materia seleccionada
const materiaActual = computed(() => {
  return materias.value.find(
      m => m.codigo === materiaSeleccionada.value
  )
})

// Obtener los profesores
const maestros = computed(() => {
  return materiaActual.value?.maestros || []
})

// Obtener el profesor seleccionado
const maestroActual = computed(() => {
  return maestros.value.find(
      m => m.nombre === maestroSeleccionado.value
  )
})
</script>

<template>
  <main>
    <header>
      <h1>Academia Hextech</h1>

      <p v-if="datosCompletos">
        {{ datosCompletos.carrera }}
      </p>

      <SelectorMaterias
          v-if="datosCompletos"
          :semestres="semestres"
          :materias="materias"
          :maestros="maestros"
          v-model:semestre="semestreSeleccionado"
          v-model:materia="materiaSeleccionada"
          v-model:maestro="maestroSeleccionado"
      />
    </header>

    <div class="contenido">

      <MateriaPanel
          v-if="materiaActual"
          :materia="materiaActual"
      />

      <ProfesorCard
          v-if="maestroActual"
          :maestro="maestroActual"
      />

    </div>
  </main>
</template>
