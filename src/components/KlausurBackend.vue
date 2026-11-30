<script setup lang="ts">
import { ref, onMounted } from 'vue'

const API_URL = import.meta.env.VITE_API_URL ?? 'http://localhost:8080'

interface KlausurEntry {
  id?: number
  klausur: string
  themen: string
  done: boolean
}

const klausuren = ref<KlausurEntry[]>([])
const klausur = ref('')
const themen = ref('')

async function ladeKlausuren() {
  const response = await fetch(`${API_URL}/`)
  klausuren.value = await response.json()
}

async function speichern() {
  await fetch(`${API_URL}/`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ klausur: klausur.value, themen: themen.value, done: false }),
  })
  klausur.value = ''
  themen.value = ''
  await ladeKlausuren()
}

onMounted(ladeKlausuren)
</script>

<template>
  <section>
    <h2>Neue Klausur speichern</h2>
    <form @submit.prevent="speichern">
      <input v-model="klausur" placeholder="Klausur" required />
      <input v-model="themen" placeholder="Themen" />
      <button type="submit">Speichern</button>
    </form>
    <ul>
      <li v-for="eintrag in klausuren" :key="eintrag.id">
        {{ eintrag.klausur }}: {{ eintrag.themen }}
      </li>
    </ul>
  </section>
</template>
