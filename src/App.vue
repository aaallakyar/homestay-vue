<template>
  <div>
    <Header />
    <main class="container py-5" style="margin-top: 70px;">
      <h1 class="text-center mb-4" style="font-family: 'Playfair Display', serif;">Моя коллекция жилья</h1>

      <!-- Форма добавления -->
      <PlaceForm @add-place="addPlace" />

      <!-- Кнопки сортировки -->
      <SortButtons @sort="sortPlaces" />

      <!-- Сетка карточек (Bootstrap row + col) -->
      <div class="row g-4">
        <div v-for="place in sortedPlaces" :key="place.id" class="col-md-6 col-lg-4">
          <PlaceCard :place="place" @delete-place="deletePlace" />
        </div>
      </div>

      <!-- Если коллекция пуста -->
      <div v-if="places.length === 0" class="alert alert-info text-center mt-4">
        Пока нет добавленных объектов. Добавьте первый!
      </div>
    </main>
    <Footer />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'
import PlaceForm from './components/PlaceForm.vue'
import PlaceCard from './components/PlaceCard.vue'
import SortButtons from './components/SortButtons.vue'

// Начальные данные (взяты из практики 8)
const places = ref([
  {
    id: 1,
    title: 'Париж',
    description: 'Романтичная квартира в центре, рядом с Эйфелевой башней',
    price: 5000,
    image: 'https://images.pexels.com/photos/699466/pexels-photo-699466.jpeg?w=300&h=200&fit=crop',
    rating: 5
  },
  {
    id: 2,
    title: 'Рим',
    description: 'Уютная студия в историческом районе, до Колизея 10 минут пешком',
    price: 4500,
    image: 'https://images.pexels.com/photos/1797161/pexels-photo-1797161.jpeg?w=300&h=200&fit=crop',
    rating: 5
  },
  {
    id: 3,
    title: 'Барселона',
    description: 'Апартаменты с видом на море, рядом с парком Гуэля',
    price: 4800,
    image: 'https://images.pexels.com/photos/1388030/pexels-photo-1388030.jpeg?w=300&h=200&fit=crop',
    rating: 5
  },
  {
    id: 4,
    title: 'Токио',
    description: 'Современная студия в районе Сибуя, рядом метро',
    price: 7000,
    image: 'https://images.pexels.com/photos/2614818/pexels-photo-2614818.jpeg?w=300&h=200&fit=crop',
    rating: 5
  }
])

// Переменная для сортировки
const sortKey = ref('title') // title, price, rating

// Вычисляемый список – отсортированный массив
const sortedPlaces = computed(() => {
  return [...places.value].sort((a, b) => {
    if (sortKey.value === 'title') return a.title.localeCompare(b.title)
    if (sortKey.value === 'price') return a.price - b.price
    if (sortKey.value === 'rating') return b.rating - a.rating
    return 0
  })
})

// Методы
const addPlace = (newPlace) => {
  places.value.push({
    id: Date.now(),
    ...newPlace
  })
}

const deletePlace = (id) => {
  places.value = places.value.filter(p => p.id !== id)
}

const sortPlaces = (key) => {
  sortKey.value = key
}
</script>

<style>
/* Глобальные стили (пастельная тема) */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Playfair+Display:wght@400;500;600&display=swap');

body {
  background-color: #faf7f2;
  font-family: 'Inter', sans-serif;
  color: #3a3a3a;
  overflow-x: hidden;
}

h1, h2, h3, .card-title {
  font-family: 'Playfair Display', serif !important;
  font-weight: 500 !important;
  letter-spacing: -0.02em;
  color: #2c2c2c;
}

/* Переопределение кнопок Bootstrap */
.btn-primary {
  background-color: #c7b5a6 !important;
  border-color: #b8a89a !important;
  border-radius: 40px !important;
  padding: 0.6rem 1.5rem !important;
  transition: all 0.3s ease !important;
}
.btn-primary:hover {
  background-color: #b8a89a !important;
  transform: translateY(-2px);
}
.btn-outline-secondary {
  border-radius: 40px !important;
  border-color: #c7b5a6 !important;
  color: #b8a89a !important;
}
.btn-outline-secondary:hover {
  background-color: #c7b5a6 !important;
  border-color: #c7b5a6 !important;
  color: white !important;
}
</style>