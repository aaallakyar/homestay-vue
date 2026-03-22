<template>
    <nav class="navbar navbar-expand-lg fixed-top" style="background: rgba(250,247,242,0.98); backdrop-filter: blur(12px);">
        <div class="container">
            <a class="navbar-brand" href="#" style="font-weight: bold; font-size: 1.2rem;">
                <i class="bi bi-house-heart"></i> HomeStay
            </a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav me-auto">
                    <li class="nav-item"><a class="nav-link" href="#">Главная</a></li>
                    <li class="nav-item"><a class="nav-link" href="#catalog">Каталог</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">Контакты</a></li>
                </ul>
                <form class="d-flex" @submit.prevent="search">
                    <input class="form-control me-2" type="search" placeholder="Поиск жилья..." v-model="searchQuery">
                    <button class="btn btn-outline-success" type="submit">Поиск</button>
                </form>
            </div>
        </div>
    </nav>
</template>

<script setup>
import { ref } from 'vue'

const searchQuery = ref('')
const search = () => {
    if (searchQuery.value.trim()) {
        alert(`Поиск: ${searchQuery.value}\nНайдено 15 вариантов жилья по вашему запросу.`)
    } else {
        alert('Пожалуйста, введите запрос для поиска.')
    }
}
</script>

<style scoped>
.navbar-brand i {
    color: #2185d0;
    margin-right: 5px;
}
.nav-link {
    color: #3a3a3a !important;
}
.nav-link:hover {
    color: #b8a89a !important;
}
.btn-outline-success {
    border-color: #c7b5a6 !important;
    color: #b8a89a !important;
}
.btn-outline-success:hover {
    background-color: #c7b5a6 !important;
    border-color: #c7b5a6 !important;
    color: white !important;
}
</style>