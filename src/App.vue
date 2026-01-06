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

  onMounted(() => {
    guitars.value = db
    
    if (db[3]) {
      guitar.value = db[3]
    }

    const cartStorage = localStorage.getItem('cart')
    if (cartStorage) {
      cart.value = JSON.parse(cartStorage) as Guitar[]
    }
  })

  const saveLocalStorage = (): void => {
    localStorage.setItem('cart', JSON.stringify(cart.value))
  }

  const addCart = (selected: Guitar): void => {
    const existCart = cart.value.findIndex(product => product.id === selected.id)

    if (existCart >= 0) {
      const product = cart.value[existCart]
      if (product && product.cantidad !== undefined) {
        product.cantidad++
      }
    } else {
      // aquí inicializamos cantidad explícitamente
      selected.cantidad = 1
      cart.value.push(selected)
    }
 
  }

  const decrementQuantity = (id: number): void => {
    const product = cart.value.find(p => p.id === id)
    if (!product) return

    if (product.cantidad! <= 1) return
      product.cantidad!--
  }

  const incrementQuantity = (id: number): void => {
    const product = cart.value.find(p => p.id === id)
    if (!product) return

    if (product.cantidad! >= 5) return
      product.cantidad!++
  }

  const deleteProduct = (id: number): void => {
    cart.value = cart.value.filter(product => product.id !== id)
  }

  const emptyCart = (): void => {
    cart.value = []
  }
</script>

<template>
  <Header 
    v-if="guitar"
    :cart="cart"
    :guitar="guitar"
    @increment-quantity="incrementQuantity"
    @decrement-quantity="decrementQuantity"
    @add-cart="addCart"
    @delete-product="deleteProduct"
    @empty-cart="emptyCart"
  />
  <main class="container-xl mt-5">
    <h2 class="text-center">Nuestra Colección</h2>

    <div class="row mt-5">
      <Guitar 
        v-for="guitar in guitars"
        :key="guitar.id"
        :guitar="guitar"
        @add-cart="addCart"
      />
    </div>
  </main>

  <Footer />

</template>

<style scoped>

</style>
