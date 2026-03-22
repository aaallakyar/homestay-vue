<template>
    <div class="card h-100 shadow-sm border-0" style="border-radius: 24px; overflow: hidden;">
        <img :src="place.image" class="card-img-top" :alt="place.title" style="height: 200px; object-fit: cover;">
        <div class="card-body">
            <h5 class="card-title">{{ place.title }}</h5>
            <p class="card-text text-muted">{{ place.description }}</p>
            <p class="card-text"><strong>{{ formatPrice(place.price) }} ₽/ночь</strong></p>
            <div class="d-flex justify-content-between align-items-center">
                <span class="badge bg-warning text-dark">⭐ {{ place.rating }}</span>
                <button class="btn btn-sm btn-outline-danger" @click="$emit('deletePlace', place.id)">Удалить</button>
            </div>
        </div>
    </div>
</template>

<script setup>
defineProps(['place'])
defineEmits(['deletePlace'])

const formatPrice = (price) => {
    return price.toLocaleString('ru-RU')
}
</script>

<style scoped>
.card {
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.card:hover {
    transform: translateY(-6px);
    box-shadow: 0 25px 40px -15px rgba(199, 181, 166, 0.2);
}
.card-img-top {
    transition: transform 0.6s ease;
}
.card:hover .card-img-top {
    transform: scale(1.05);
}
</style>