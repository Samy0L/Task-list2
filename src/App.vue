<script setup>
import { ref } from "vue"
import Ceas from "./Ceas.vue"

const CREDENTIALS = {
    email: "radu.crisan@emanuel.ro",
    password: "123456",
}

const title = "Task List"

const isAuthenticate = ref(false)
const email = ref("")
const password = ref("")

// function login() {
//     alert("Login clicked!")
// }
function login(event) {
    event.preventDefault()
    if (email.value === CREDENTIALS.email && password.value === CREDENTIALS.password) {
        isAuthenticate.value = true
    } else {
        isAuthenticate.value = false
    }
}

function writeEmail(event) {
    email.value = event.target.value
}
</script>

const showPassword = ref(false)

<template>
    <main class="flex min-h-screen items-center justify-center bg-slate-100 p-4">
        <!-- <form @submit="login" class="w-full max-w-sm space-y-4 rounded-2xl bg-white p-8 shadow"> -->
        <form v-if="!isAuthenticate" class="w-full max-w-sm space-y-4 rounded-2xl bg-white p-8 shadow">
            <h1 class="text-2xl font-bold text-brand">
                <i class="bi bi-check2-square"></i> {{ title }} <br />
                <!-- <span class="text-sm font-normal text-slate-500">{{ message }}</span> -->
            </h1>
            <label class="block">
                E-mail
                <!-- <input type="email" @input="email = $event.target.value" class="mt-1 w-full rounded-lg border px-3 py-2" /> -->
                <!-- <input type="email" @input="writeEmail($event)" class="mt-1 w-full rounded-lg border px-3 py-2" /> -->
                <input type="email" v-model="email" class="mt-1 w-full rounded-lg border px-3 py-2" />
            </label>
            <label class="block">
                Parolă
                <input :type="showPassword ? 'text' : 'password'" v-model="password" class="mt-1 w-full rounded-lg border px-3 py-2" />
                <i @click="showPassword = !showPassword" :class="showPassword ? 'bi bi-eye-slash' : 'bi bi-eye'" class="absolute right-3 top-1/2 -translate-y-1/2 cursor-pointer text-lg text-slate-400"></i>
            </label>
            <!-- <button type="submit" class="w-full rounded-lg bg-brand py-2 font-semibold text-white"> -->
            <button @click="login" class="w-full rounded-lg bg-brand py-2 font-semibold text-white">
                Intră
            </button>
        </form>
        <div v-else>
            <Ceas />
            <br />
            <button @click="isAuthenticate = false" class="w-full rounded-lg bg-brand py-2 font-semibold text-white">
                Iesire
            </button>
        </div>
    </main>
</template>

<style scoped></style>