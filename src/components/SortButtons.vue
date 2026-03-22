<template>
    <div class="btn-group mb-4" role="group">
        <button class="btn btn-outline-secondary" @click="$emit('sort', 'title')">По названию</button>
        <button class="btn btn-outline-secondary" @click="$emit('sort', 'price')">По цене (возр.)</button>
        <button class="btn btn-outline-secondary" @click="$emit('sort', 'rating')">По рейтингу (убыв.)</button>
    </div>
</template>

<script setup>
defineEmits(['sort'])
</script>