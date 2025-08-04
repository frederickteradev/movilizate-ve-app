<template>
  <q-page class="q-pa-md bg-white text-dark">
    <!-- HEADER -->
    <q-toolbar class="bg-white text-dark">
      <q-toolbar-title> ➕ Agregar Negocio </q-toolbar-title>
    </q-toolbar>

    <!-- FORMULARIO VISUAL -->
    <q-form class="q-gutter-md q-mt-md">
      <q-input filled label="Nombre del negocio" v-model="nombre" :dense="true" color="primary" />

      <q-input filled label="Dirección" v-model="direccion" :dense="true" color="primary" />

      <!-- Selección de categoría -->
      <q-select
        filled
        v-model="categoria"
        :options="categorias"
        label="Categoría"
        :dense="true"
        color="secondary"
      />

      <!-- Lugar para mapa más adelante -->
      <div class="q-pa-md bg-grey-2 text-grey text-center rounded-borders">mapa 📍</div>

      <!-- Botón para enviar -->
      <q-btn label="Guardar negocio" icon="check_circle" color="positive" class="q-mt-md" no-caps />
    </q-form>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const nombre = ref('')
const direccion = ref('')
const categoria = ref(null)
const categorias = ['Comida', 'Ropa', 'Papelería', 'Farmacia', 'Otro']
</script>
