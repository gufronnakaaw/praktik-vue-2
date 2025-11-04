<template>
  <p>list data cuaca jakarta</p>

  <p v-if="loading">loading..</p>
  <p v-else-if="errorMessage">{{errorMessage}}</p>
  <div v-else class="container">
    <div class="card" v-for="item in showData">
      <p>{{ item.time }}</p>
      <p>{{item.value}}</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { onMounted, ref } from 'vue'
import type { ResponseWeather } from './response'

const loading = ref<boolean>(true)
const errorMessage = ref<string>('')
const showData = ref<{time: string, value: string}[] | []>([])

onMounted(async () => {
  try {
    const response = await fetch('https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m')

    if(!response.ok){
      throw new Error('Sesuatu telah terjadi')
    }

    const data: ResponseWeather = await response.json()

    showData.value = data.hourly.time.map((el, i) => {
      return {
        time: new Date(el).toLocaleString('id-ID', {
          dateStyle: 'full',
          timeStyle: 'short'
        }),
        value: `${data.hourly.temperature_2m[i]}${data.hourly_units.temperature_2m}` as string
      }
    })

  } catch (error: any) {
    errorMessage.value = error.message
  } finally {
    loading.value = false;
  }
})

</script>

<style scoped>
.container {
  display: flex;
  flex-wrap: wrap;
  width: 650px;
}

.card {
  padding: 0 10px;
  text-align: center;
  background: gray;
  border: 1px solid black;
  border-radius: 10px;
  width: 150px;
  margin: 2px;
}
</style>