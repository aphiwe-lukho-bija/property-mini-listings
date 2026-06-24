<script setup>
import { ref, computed, watch } from 'vue'
import PropertyCard from '../components/PropertyCard.vue'

// Local data - no backend needed
const properties = ref([
  { id: 1, title: 'Sea Point Studio', location: 'Sea Point', price: 1200, type: 'Studio', image: 'https://images.unsplash.com/photo-1522708323590-d24dbb6b0267?w=600&q=80', available: true },
  { id: 2, title: 'Bo-Kaap Colour House', location: 'Bo-Kaap', price: 1800, type: 'Apartment', image: 'https://images.unsplash.com/photo-1502672023488-70e25813eb80?w=600&q=80', available: true },
  { id: 3, title: 'Camps Bay Beachfront', location: 'Camps Bay', price: 3500, type: 'Penthouse', image: 'https://images.unsplash.com/photo-1493809842364-78817add7ffb?w=600&q=80', available: false },
  { id: 4, title: 'Woodstock Loft', location: 'Woodstock', price: 1600, type: 'Loft', image: 'https://images.unsplash.com/photo-1484154218962-a197022b5858?w=600&q=80', available: true },
  { id: 5, title: 'Green Point 1-Bed', location: 'Green Point', price: 1400, type: 'Apartment', image: 'https://images.unsplash.com/photo-1560448204-e02f11c3d0e2?w=600&q=80', available: true },
  { id: 6, title: 'Observatory Cottage', location: 'Observatory', price: 1100, type: 'Cottage', image: 'https://images.unsplash.com/photo-1570129477492-45c003edd2be?w=600&q=80', available: false },
])

// State for filters + bookmarks
const searchQuery = ref('')
const sortOrder = ref('low') // 'low' or 'high'
const favourites = ref(JSON.parse(localStorage.getItem('hb-favs') || '[]'))

watch(favourites, (newVal) => {
  localStorage.setItem('hb-favs', JSON.stringify(newVal))
}, { deep: true })

const toggleFavourite = (id) => {
  favourites.value.includes(id)
    ? favourites.value = favourites.value.filter(f => f !== id)
    : favourites.value.push(id)
}

const filteredAndSorted = computed(() => {
  let list = properties.value.filter(p =>
    p.title.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
    p.location.toLowerCase().includes(searchQuery.value.toLowerCase())
  )

  return list.sort((a, b) =>
    sortOrder.value === 'low' ? a.price - b.price : b.price - a.price
  )
})

const totalCount = computed(() => properties.value.length)
const activeCount = computed(() => properties.value.filter(p => p.available).length)
</script>

<template>
  <div class="container">
    <header>
      <h1>Homes & Beyond</h1>
      <p>Showing {{ filteredAndSorted.length }} of {{ totalCount }} listings • {{ activeCount }} available</p>

      <div class="controls">
        <input v-model="searchQuery" placeholder="Search by title or location..." class="search" />
        <button @click="sortOrder = sortOrder === 'low' ? 'high' : 'low'">
          Price: {{ sortOrder === 'low' ? 'Low → High' : 'High → Low' }}
        </button>
      </div>
    </header>

    <main class="grid">
      <PropertyCard
        v-for="p in filteredAndSorted"
        :key="p.id"
        :property="p"
        :is-fav="favourites.includes(p.id)"
        @toggle-fav="toggleFavourite"
      />
    </main>
  </div>
</template>

<style>
:root { --brand: #0ea5e9; }
* { box-sizing: border-box; }
body { font-family: system-ui, sans-serif; background: #f8fafc; margin: 0; color: #0f172a; }
.container { max-width: 1200px; margin: 0 auto; padding: 32px 16px; }
header { text-align: center; margin-bottom: 28px; }
h1 { color: var(--brand); margin: 0 0 8px; font-size: 2.2rem; }
.controls { display: flex; gap: 12px; justify-content: center; margin-top: 16px; flex-wrap: wrap; }
.search { padding: 12px 16px; border: 1px solid #cbd5e1; border-radius: 10px; width: 320px; max-width: 100%; font-size: 16px; }
button { padding: 12px 18px; border: 1px solid var(--brand); background: var(--brand); color: white; border-radius: 10px; cursor: pointer; font-weight: 600; }
.grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 24px; }
</style>
