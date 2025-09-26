<script setup>
import { ref } from 'vue'
import ToDOListOptionsAPI from './components/ToDOListOptionsAPI.vue'
import ToDoListCompositionsAPI from './components/ToDoListCompositionsAPI.vue'

const useOptionsAPI = ref(true)
</script>

<template>
  <div class="bg-gray-100 min-h-screen flex items-center justify-center">
    <div class="bg-white p-8 rounded-lg shadow-xl w-full max-w-xl">
      <h1 class="text-3xl font-bold mb-4 text-center text-blue-800">
        To-Do List
        <span v-if="useOptionsAPI" class="text-blue-500">(Options API)</span>
        <span v-else class="text-green-500">(Composition API)</span>
      </h1>
      <button
        @click="useOptionsAPI = !useOptionsAPI"
        class="w-full py-2 px-4 mb-6 rounded-md text-white font-semibold transition-colors duration-200"
        :class="useOptionsAPI ? 'bg-green-500 hover:bg-green-600' : 'bg-blue-500 hover:bg-blue-600'"
      >
        切換為 {{ useOptionsAPI ? 'Composition API' : 'Options API' }}
      </button>

      <div v-if="useOptionsAPI">
        <ToDOListOptionsAPI />
      </div>
      <div v-else>
        <ToDoListCompositionsAPI />
      </div>
    </div>
  </div>
</template>

<style scoped></style>
