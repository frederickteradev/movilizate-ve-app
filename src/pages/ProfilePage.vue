<template>
  <q-page class="q-pa-md">
    <div class="text-center">
      <q-avatar size="80px">
        <img src="https://cdn.quasar.dev/img/avatar2.jpg" />
      </q-avatar>
      <h5 class="q-mt-md">Roxana Pérez</h5>
      <p class="text-caption">Usuario • Venezuela</p>
    </div>

    <q-separator class="q-my-md" />

    <q-list bordered class="rounded-borders">
      <q-item clickable v-ripple>
        <q-item-section avatar><q-icon name="star" /></q-item-section>
        <q-item-section>Mis Favoritos</q-item-section>
      </q-item>

      <q-item clickable v-ripple>
        <q-item-section avatar><q-icon name="store" /></q-item-section>
        <q-item-section>Mis Negocios</q-item-section>
      </q-item>

      <q-item clickable v-ripple>
        <q-item-section avatar><q-icon name="settings" /></q-item-section>
        <q-item-section>Ajustes</q-item-section>
      </q-item>

      <q-item clickable v-ripple>
        <q-item-section avatar><q-icon name="brightness_4" /></q-item-section>
        <q-item-section>Modo oscuro</q-item-section>
        <q-item-section side>
          <q-toggle v-model="darkMode" />
        </q-item-section>
      </q-item>

      <q-item clickable v-ripple>
        <q-item-section avatar><q-icon name="logout" /></q-item-section>
        <q-item-section>Cerrar sesión</q-item-section>
      </q-item>
    </q-list>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'
const darkMode = ref(false)
</script>
