<template>
    <div class="card mb-4 p-3 border-0 shadow-sm" style="border-radius: 24px;">
        <h3 class="mb-3">Добавить новое жильё</h3>
        <form @submit.prevent="submitForm">
            <div class="row g-3">
                <div class="col-md-6">
                    <label class="form-label">Название *</label>
                    <input type="text" class="form-control" v-model="form.title" required>
                </div>
                <div class="col-md-6">
                    <label class="form-label">Описание *</label>
                    <input type="text" class="form-control" v-model="form.description" required>
                </div>
                <div class="col-md-3">
                    <label class="form-label">Цена (₽/ночь) *</label>
                    <input type="number" class="form-control" v-model.number="form.price" required min="0">
                </div>
                <div class="col-md-3">
                    <label class="form-label">Рейтинг (1-5) *</label>
                    <input type="number" class="form-control" v-model.number="form.rating" required min="1" max="5">
                </div>
                <div class="col-md-6">
                    <label class="form-label">URL фото *</label>
                    <input type="url" class="form-control" v-model="form.image" required placeholder="https://...">
                </div>
                <div class="col-12">
                    <button type="submit" class="btn btn-primary">Добавить</button>
                </div>
            </div>
        </form>
    </div>
</template>

<script setup>
import { reactive } from 'vue'

const emit = defineEmits(['addPlace'])

const form = reactive({
    title: '',
    description: '',
    price: 0,
    rating: 5,
    image: ''
})

const submitForm = () => {
    // Простая валидация
    if (!form.title || !form.description || !form.price || !form.rating || !form.image) {
        alert('Пожалуйста, заполните все поля')
        return
    }
    if (form.rating < 1 || form.rating > 5) {
        alert('Рейтинг должен быть от 1 до 5')
        return
    }
    emit('addPlace', { ...form })
    // Сброс формы
    form.title = ''
    form.description = ''
    form.price = 0
    form.rating = 5
    form.image = ''
}
</script>