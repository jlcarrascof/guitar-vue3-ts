<script setup lang="ts">
    import type { Guitar } from '../data/guitars'

    // Tipamos la prop "guitar" con la interface Guitar
    const props = defineProps<{
    guitar: Guitar
    }>()

    // Tipamos el evento "add-cart" para que reciba un Guitar
    const emit = defineEmits<{
    (e: 'add-cart', guitar: Guitar): void
    }>()
</script>

<template>
  <div class="col-md-6 col-lg-4 my-4 row align-items-center">
    <div class="col-4">
      <img
        class="img-fluid"
        :src="'/img/' + props.guitar.imagen + '.jpg'"
        :alt="'imagen guitarra ' + props.guitar.nombre"
      />
    </div>
    <div class="col-8">
      <h3 class="text-black fs-4 fw-bold text-uppercase">
        {{ props.guitar.nombre }}
      </h3>
      <p>{{ props.guitar.descripcion }}</p>
      <p class="fw-black text-primary fs-3">${{ props.guitar.precio }}</p>
      <button
        type="button"
        class="btn btn-dark w-100"
        @click="emit('add-cart', props.guitar)"
      >
        Agregar al Carrito
      </button>
    </div>
  </div>
</template>

<style lang="scss" scoped>

</style>