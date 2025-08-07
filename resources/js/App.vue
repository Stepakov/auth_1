<template>
    <LoginForm />
</template>

<script setup>
import LoginForm from './components/LoginForm.vue'
import axios from 'axios'
import { onMounted } from 'vue'

onMounted(async () => {
    const token = localStorage.getItem('token')
    if (token) {
        axios.defaults.headers.common['Authorization'] = `Bearer ${token}`
        try {
            const response = await axios.get('http://localhost:8000/api/user')
            console.log('Пользователь:', response.data)
        } catch (e) {
            console.warn('Ошибка токена или неавторизован')
        }
    }
})
</script>
