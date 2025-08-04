<template>
  <q-page class="q-pa-none bg-white text-dark">
    <!-- MAPA PLACEHOLDER -->
    <div class="map-placeholder">
      <div class="text-grey text-center">mapa 🗺️</div>
    </div>

    <!-- BOTÓN flotante: Mi ubicación -->
    <q-btn round color="primary" icon="my_location" class="q-fab-bottom-right q-ma-md shadow-8" />

    <!-- BOTÓN flotante: Filtros -->
    <q-btn round color="secondary" icon="filter_alt" class="q-fab-bottom-left q-ma-md shadow-4" />

    <!-- BARRA SUPERIOR flotante con buscador -->
    <div class="search-bar">
      <q-input
        filled
        dense
        rounded
        placeholder="Buscar negocios..."
        class="bg-white shadow-2"
        v-model="buscar"
        color="primary"
        clearable
        debounce="300"
      >
        <template v-slot:prepend>
          <q-icon name="search" />
        </template>
      </q-input>
    </div>

    <!-- BOTÓN flotante de ayuda -->
    <q-btn
      flat
      icon="help_outline"
      class="q-fab-top-right q-ma-sm bg-white shadow-3"
      color="primary"
      round
    />
  </q-page>
</template>

<script setup>
import { ref } from 'vue'
const buscar = ref('')
</script>

<style scoped>
.map-placeholder {
  height: calc(100vh - 50px); /* Header ocupa 50px */
  background-color: #e0e0e0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  position: relative;
}

.search-bar {
  position: absolute;
  top: 10px;
  left: 10px;
  right: 10px;
  z-index: 10;
}
</style>
