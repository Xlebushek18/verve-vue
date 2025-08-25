<script setup>
import { computed, provide, ref, watch } from 'vue'
import VerveDrawer from './components/VerveDrawer.vue'
import VerveHeader from './components/VerveHeader.vue'

/*Начало логики корзины*/
const cart = ref([])


const drawerOpen = ref(false)

const totalPrice = computed(() => cart.value.reduce((acc, item) => acc + item.price, 0))
const vatPrice = computed(() => Math.round((totalPrice.value * 5) / 100))
const totalWithVat = computed(() => totalPrice.value + vatPrice.value)



const closeDrawer = () => {
  drawerOpen.value = false
}

const openDrawer = () => {
  drawerOpen.value = true
}

const addToCart = (item) => {
  cart.value.push(item)
  item.isAdded = true
}

const removeFromCart = (item) => {
  cart.value.splice(cart.value.indexOf(item), 1)
  item.isAdded = false
}

watch(
  cart,
  () => {
    localStorage.setItem('cart', JSON.stringify(cart.value ?? []))
  },
  { deep: true },
)

provide('cart', {
  cart,
  closeDrawer,
  openDrawer,
  addToCart,
  removeFromCart,
})

/*Конец логики корзины*/
</script>

<template>
  <VerveDrawer
    v-if="drawerOpen"
    :total-price="totalPrice"
    :vat-price="vatPrice"
    :total-with-vat="totalWithVat"
  />

  <div class="w-4/5 m-auto bg-white rounded-xl shadow-xl mt-14">
    <VerveHeader :total-with-vat="totalWithVat" @open-drawer="openDrawer" />
    <div class="p-10">
      <router-view>
        
      </router-view>
    </div>
  </div>
</template>
