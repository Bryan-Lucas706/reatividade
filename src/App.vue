<script setup>
// vamos importar componentes aqui depois
import CounterSection from './components/CounterSection.vue'
import UserSection from './components/UserSection.vue';
import CommunicationSection from './components/CommunicationSection.vue'
import LifecycleSection from './components/LifecycleSection.vue'

</script>

<template>
  <div class="container py-4">
    <h1 class="text-center text-success mb-2">Reatividade no Vue 3</h1>
    <CounterSection />  
    <UserSection />
    <CommunicationSection />
    <LifecycleSection />
  </div>
</template>