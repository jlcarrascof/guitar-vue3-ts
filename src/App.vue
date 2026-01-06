<script setup lang="ts">
  import { ref, onMounted, watch } from 'vue'
  import { db } from './data/guitars'
  import Guitar from './components/Guitar.vue'
  import Header from './components/Header.vue'
  import Footer from './components/Footer.vue'

interface Guitar {
  id: number
  nombre: string
  imagen: string
  descripcion: string
  precio: number
  cantidad?: number   // optional
}

const guitars = ref<Guitar[]>([])
const cart = ref<Guitar[]>([])
const guitar = ref<Guitar | null>(null)

watch(cart, () => {
  saveLocalStorage()
}, { deep: true })




</script>

<template>

</template>

<style scoped>

</style>
