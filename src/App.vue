<script setup>

import {ref, onMounted, watch} from 'vue';
import {db} from "./data/guitarras.js";
import Guitarra from "./components/Guitarra.vue";
import Header from "./components/Header.vue";
import Footer from "./components/Footer.vue";

const guitarras = ref([]);
const carrito = ref([]);
const guitarra = ref({});

watch(carrito, () => {
      guardarCarrito()
    }, {
      deep: true
    }
);

onMounted(() => {
  guitarras.value = db;
  guitarra.value = db[3];

  const carritoLocal = localStorage.getItem('carrito');
  if (carritoLocal) carrito.value = JSON.parse(carritoLocal);
})

const guardarCarrito = () => {
  localStorage.setItem('carrito', JSON.stringify(carrito.value));
}

const agregarCarrito = (guitarra) => {
  const existe = carrito.value.findIndex(producto => producto.id === guitarra.id)
  if (existe >= 0) {
    carrito.value[existe].cantidad++;
  } else {
    guitarra.cantidad = 1
    carrito.value.push(guitarra);
  }

}

const decrementarCatidad = (id) => {
  const index = carrito.value.findIndex(producto => producto.id === id);
  if (carrito.value[index].cantidad <= 1) return;
  carrito.value[index].cantidad--;
}

const incrementarCatidad = (id) => {
  const index = carrito.value.findIndex(producto => producto.id === id);
  if (carrito.value[index].cantidad >= 5) return;
  carrito.value[index].cantidad++;
}

const elminarProducto = (id) => {
  carrito.value = carrito.value.filter(producto => producto.id !== id);
}

const vaciarCarrito = () => {
  carrito.value = [];
}

</script>
<template>
  <Header
      :carrito="carrito"
      :guitarra="guitarra"
      @incrementar-catidad="incrementarCatidad"
      @decrementar-catidad="decrementarCatidad"
      @agregar-carrito="agregarCarrito"
      @elminar-producto="elminarProducto"
      @vaciar-carrito="vaciarCarrito"

  />
  <main class="container-xl mt-5">
    <h2 class="text-center">Nuestra Colección</h2>
    <div class="row mt-5">
      <Guitarra
          v-for="guitarra in guitarras"
          :guitarra="guitarra"
          @agregar-carrito="agregarCarrito"
      />
    </div>
  </main>
  <Footer/>
</template>
