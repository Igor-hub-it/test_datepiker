<template>
  <div class="bg-white rounded-xl shadow-lg p-6">
    <div class="flex items-center mb-6">
        <div class="w-full flex items-center justify-between space-x-2">
            <button 
                @click="goPrevMonth"
                class="p-2 hover:bg-gray-100 rounded-lg transition-colors"
                title="Предыдущий месяц"
            >
                <
            </button>
         
            <h2 class="text-2xl font-bold text-gray-800">
                {{ currentMonthName }} {{ currentYear }}
            </h2>

            <button 
                @click="goNextMonth"
                class="p-2 hover:bg-gray-100 rounded-lg transition-colors"
                title="Следующий месяц"
            >
                >
            </button>
      </div>
    </div>

    <div class="grid grid-cols-7 gap-1 mb-2">
      <div 
        v-for="day in weekDays" 
        :key="day"
        class="text-center py-2 text-sm font-medium text-gray-500"
      >
        {{ day }}
      </div>
    </div>

    <div class="grid grid-cols-7 gap-1">
      <div 
        v-for="day in calendarDays" 
        :key="day.date"
        :class="[
          'p-3 text-center cursor-pointer rounded-lg transition-colors min-h-[60px] flex flex-col items-center justify-center',
          day.isCurrentMonth 
            ? 'hover:bg-blue-50 hover:text-blue-600' 
            : 'text-gray-300',
          day.isToday 
            ? 'bg-blue-500 text-white hover:bg-blue-600' 
            : '',
          day.isSelected 
            ? 'bg-blue-100 text-blue-800 border-2 border-blue-300' 
            : '',
          day.isCurrentMonth && !day.isToday && !day.isSelected 
            ? 'text-gray-700' 
            : ''
        ]"
        @click="selectDate(day)"
      >
        <span class="text-sm font-medium">{{ day.dayOfMonth }}</span>
      </div>
    </div>

    <div v-if="selectedDate" class="mt-6 p-4 bg-gray-50 rounded-lg">
      <h3 class="font-semibold text-gray-800 mb-2">
        {{ language === 'ru' ? 'Выбранная дата:' : 'Selected date:' }} {{ formatDate(selectedDate) }}
      </h3>
    </div>

    <div class="flex items-center space-x-2">
        <span class="text-sm font-medium text-gray-700 mr-2">Язык:</span>
        <button 
          @click="setLang('ru')"
          class="px-3 py-1 rounded-lg text-sm font-medium transition-colors bg-gray-200 text-gray-700 hover:bg-gray-300"
        >
          RU
        </button>
        <button 
          @click="setLang('en')"
          class="px-3 py-1 rounded-lg text-sm font-medium transition-colors bg-gray-200 text-gray-700 hover:bg-gray-300"
        >
          EN
        </button>
      </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'


const currentDate = ref(new Date())
const selectedDate = ref(null)
const language = ref('ru')
const emit = defineEmits(['dateSelected'])

const props = defineProps({
    initialDate: {
        type: String,
    }
})

const weekDays = computed(() => {
  if (language.value === 'ru') {
    return ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс']
  } else {
    return ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
  }
})

const currentYear = computed(() => currentDate.value.getFullYear())
const currentMonth = computed(() => currentDate.value.getMonth())

const currentMonthName = computed(() => {
  if (language.value === 'ru') {
    const months = [
      'Январь', 'Февраль', 'Март', 'Апрель', 'Май', 'Июнь',
      'Июль', 'Август', 'Сентябрь', 'Октябрь', 'Ноябрь', 'Декабрь'
    ]
    return months[currentMonth.value]
  } else {
    const months = [
      'January', 'February', 'March', 'April', 'May', 'June',
      'July', 'August', 'September', 'October', 'November', 'December'
    ]
    return months[currentMonth.value]
  }
})

const calendarDays = computed(() => {
  const year = currentYear.value
  const month = currentMonth.value
  
  const firstDay = new Date(year, month, 1)
  const lastDay = new Date(year, month + 1, 0)
  
  let firstDayOfWeek = firstDay.getDay()
  if (firstDayOfWeek === 0) firstDayOfWeek = 7
  
  const prevMonthDays = firstDayOfWeek - 1
  const currentMonthDays = lastDay.getDate()
  const nextMonthDays = 42 - (prevMonthDays + currentMonthDays)
  
  const days = []
  
  for (let i = prevMonthDays; i > 0; i--) {
    const date = new Date(year, month, -i + 1)
    days.push({
      date: date,
      dayOfMonth: date.getDate(),
      isCurrentMonth: false,
      isToday: isToday(date),
      isSelected: isSelectedDate(date)
    })
  }
  
  for (let i = 1; i <= currentMonthDays; i++) {
    const date = new Date(year, month, i)
    days.push({
      date: date,
      dayOfMonth: date.getDate(),
      isCurrentMonth: true,
      isToday: isToday(date),
      isSelected: isSelectedDate(date)
    })
  }
  
  for (let i = 1; i <= nextMonthDays; i++) {
    const date = new Date(year, month + 1, i)
    days.push({
      date: date,
      dayOfMonth: date.getDate(),
      isCurrentMonth: false,
      isToday: isToday(date),
      isSelected: isSelectedDate(date)
    })
  }
  return days
})

const isToday = (date) => {
  const today = new Date()
  return date.toDateString() === today.toDateString()
}

const isSelectedDate = (date) => {
  if (!selectedDate.value) return false
  return date.toDateString() === selectedDate.value.toDateString()
}

const selectDate = (day) => {
  if (day.isCurrentMonth) {
    selectedDate.value = day.date
    emit('dateSelected', day.date)
  }
}

const goPrevMonth = () => {
  currentDate.value = new Date(currentYear.value, currentMonth.value - 1, 1)
}

const goNextMonth = () => {
  currentDate.value = new Date(currentYear.value, currentMonth.value + 1, 1)
}


const setLang = (lang) => {
  language.value = lang
}

const formatDate = (date) => {
  const locale = language.value === 'ru' ? 'ru-RU' : 'en-US'
  return date.toLocaleDateString(locale, {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  })
}

onMounted(() => {
  console.log('onMount')

  if (props.initialDate) {
    const [year, month, day] = props.initialDate.split('-').map(Number)
    if (year && month && day) {
      const initialDate = new Date(year, month - 1, day)
      currentDate.value = initialDate
      selectedDate.value = initialDate
      emit('dateSelected', initialDate)
    }
  } else {
    const today = new Date()
    selectedDate.value = today
    emit('dateSelected', today)
  }
})

</script>

<style scoped>
</style>
