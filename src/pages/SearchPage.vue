<template>
  <q-page class="q-pa-md bg-white text-dark">
    <!-- HEADER -->
    <q-toolbar class="bg-white text-dark">
      <q-avatar size="32px" square>
        <img src="icons/logo.png" />
      </q-avatar>
      <q-toolbar-title> 🔍 Buscar </q-toolbar-title>
    </q-toolbar>

    <!-- BARRA DE BÚSQUEDA -->
    <q-input
      rounded
      outlined
      placeholder="Buscar negocios, eventos..."
      class="q-my-md"
      v-model="busqueda"
      :dense="true"
      color="primary"
    >
      <template v-slot:prepend>
        <q-icon name="search" />
      </template>
    </q-input>

    <!-- LISTADO BONITO DE RESULTADOS -->
    <q-list bordered class="rounded-borders shadow-2">
      <q-item
        v-for="item in resultados"
        :key="item.id"
        clickable
        class="q-mb-sm search-card"
        v-ripple
      >
        <q-item-section avatar>
          <q-avatar rounded size="50px">
            <img :src="item.imagen" />
          </q-avatar>
        </q-item-section>

        <q-item-section>
          <q-item-label class="text-bold text-dark">
            {{ item.nombre }}
          </q-item-label>
          <q-item-label caption class="text-grey-7">
            {{ item.categoria }} • {{ item.direccion }}
          </q-item-label>
        </q-item-section>

        <q-item-section side>
          <q-btn flat round icon="place" color="secondary" />
          <q-btn flat round icon="star_border" color="accent" />
        </q-item-section>
      </q-item>
    </q-list>

    <!-- MENSAJE VACÍO -->
    <div v-if="resultados.length === 0" class="text-center q-mt-xl text-grey">
      No hay resultados aún. Escribe algo arriba.
    </div>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const busqueda = ref('')
const resultados = [
  {
    id: 1,
    nombre: 'Heladería El Polo',
    direccion: 'Av. Libertador, esquina',
    categoria: 'Comida',
    imagen: 'https://cdn.quasar.dev/img/parallax2.jpg',
  },
  {
    id: 2,
    nombre: 'Eventos La Rumba',
    direccion: 'Frente a la plaza',
    categoria: 'Eventos',
    imagen: 'https://cdn.quasar.dev/img/mountains.jpg',
  },
]
</script>

<style scoped>
.search-card {
  border-radius: 12px;
  background: #fefefe;
  transition:
    transform 0.2s,
    box-shadow 0.2s;
}
.search-card:hover {
  transform: scale(1.01);
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}
</style>
