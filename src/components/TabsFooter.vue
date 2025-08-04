<template>
  <q-footer bordered class="bg-white text-dark">
    <q-tabs
      dense
      active-color="secondary"
      narrow-indicator
      indicator-color="accent"
      align="justify"
      v-model="tab"
      class="text-grey"
    >
      <q-route-tab name="mapa" icon="place" to="/" />
      <q-route-tab name="search" icon="search" to="/search" />
      <q-route-tab name="add" label="" icon="add_circle" class="tab-central" to="/add" />
      <q-route-tab name="favorite" alert="red" icon="favorite" to="/favorite" />
      <q-route-tab name="profile" icon="person" to="/profile" />
    </q-tabs>
  </q-footer>
</template>

<script setup>
import { ref } from 'vue'

const tab = ref('mapa')
</script>

<style scoped>
.tab-central {
  transform: scale(1.2);
  color: var(--q-secondary);
  font-weight: bold;
  background-color: #f9f9f9;
  box-shadow: 0 0 8px rgba(0, 0, 0, 0.3);
}
</style>
