<script setup>
import { ref } from 'vue'
import Calendar from './components/Calendar.vue'

const selectedDate = ref(null)

const handleDateSelected = (date) => {
  selectedDate.value = date
  console.log('дата', date)
}
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 p-4">
    <div class="container mx-auto">
      <h1 class="text-3xl font-bold text-center text-gray-800 mb-8">
        Календарь
      </h1>
      
      <div class="max-w-4xl mx-auto space-y-6">
        <Calendar @date-selected="handleDateSelected" />
      </div>
    </div>
  </div>
</template>

<style>
</style>
