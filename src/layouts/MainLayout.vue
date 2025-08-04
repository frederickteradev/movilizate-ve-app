<template>
  <q-layout view="lHh Lpr lFf">
    <headerlogo />

    <q-page-container>
      <q-page class="q-pa-none bg-white">
        <router-view />
      </q-page>
    </q-page-container>
    <TabsFooter />
  </q-layout>
</template>

<script setup>
import headerlogo from '../components/HeaderLogo.vue'
import TabsFooter from '../components/TabsFooter.vue'
</script>
