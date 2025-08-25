<script setup>
import axios from 'axios'
import { onMounted, ref } from 'vue'
import VerveCardList from '../components/VerveCardList.vue'
import VerveInfoBlock from '../components/VerveInfoBlock.vue'


const favorites = ref([])

onMounted(async () => {
  try {
    const { data } = await axios.get(
      'https://22f70fb3b507ac30.mokky.dev/favourites?_relations=items',
    )
    favorites.value = data.map((obj) => obj.item)
  } catch (error) {
    console.log(error)
  }
})
</script>

<template>
  <h2 class="text-3xl font-bold mb-8">Мои закладки</h2>

  <VerveInfoBlock
    v-if="favorites.length === 0"
    title="Закладок нет :("
    description="Вы ничего не добавляли в закладки"
    image-url="/emoji-1.png"
  />

  <div class="mt-2">
    <VerveCardList :items="favorites" is-favorites />
  </div>
</template>
