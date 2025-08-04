<template>
  <q-page class="q-pa-md bg-white text-dark">
    <!-- HEADER PERSONALIZADO -->
    <q-toolbar class="bg-white text-dark">
      <q-avatar size="32px" square>
        <img src="icons/logo.png" />
      </q-avatar>
      <q-toolbar-title> ⭐ Mis Favoritos </q-toolbar-title>
    </q-toolbar>

    <!-- LISTA DE FAVORITOS BONITA -->
    <q-list bordered class="rounded-borders shadow-3 q-mt-md">
      <q-item
        v-for="negocio in favoritos"
        :key="negocio.id"
        clickable
        class="q-mb-sm favorite-card"
        v-ripple
      >
        <q-item-section avatar>
          <q-avatar rounded size="50px">
            <img :src="negocio.imagen" />
          </q-avatar>
        </q-item-section>

        <q-item-section>
          <q-item-label class="text-bold text-primary">
            {{ negocio.nombre }}
          </q-item-label>
          <q-item-label caption class="text-grey">
            {{ negocio.direccion }}
          </q-item-label>
        </q-item-section>

        <q-item-section side>
          <q-btn flat round icon="place" color="secondary" />
          <q-btn flat round icon="delete" color="negative" />
        </q-item-section>
      </q-item>
    </q-list>

    <!-- MENSAJE SI NO HAY FAVORITOS -->
    <div v-if="favoritos.length === 0" class="text-center q-mt-xl text-grey">
      No tienes favoritos aún. 💤
    </div>
  </q-page>
</template>

<script setup>
const favoritos = [
  {
    id: 1,
    nombre: 'Arepas Don Pancho',
    direccion: 'Av. Sucre, frente al mercado',
    imagen: 'https://cdn.quasar.dev/img/parallax2.jpg',
  },
  {
    id: 2,
    nombre: 'Papelería La Nueva',
    direccion: 'Calle 10, cerca de la plaza',
    imagen: 'https://cdn.quasar.dev/img/mountains.jpg',
  },
]
</script>

<style scoped>
.favorite-card {
  border-radius: 12px;
  background: #f9f9f9;
  transition:
    transform 0.2s,
    box-shadow 0.2s;
}
.favorite-card:hover {
  transform: scale(1.02);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}
</style>
