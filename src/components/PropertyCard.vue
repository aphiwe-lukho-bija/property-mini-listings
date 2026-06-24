<script setup>
defineProps({ // Technical Scope 3
  property: { type: Object, required: true },
  isFav: { type: Boolean, default: false }
})
defineEmits(['toggle-fav']) // Technical Scope 3
</script>

<template>
  <div class="card" :class="{ unavailable:!property.available }">
    <div class="img-wrap">
      <img :src="property.image" :alt="property.title" loading="lazy" />
      <span v-if="!property.available" class="badge">Not Available</span> <!-- v-if, Objective 5 -->
      <button class="fav" @click="$emit('toggle-fav', property.id)" :aria-pressed="isFav">
        {{ isFav? '★' : '☆' }} <!-- Key Feature 6 -->
      </button>
    </div>
    <div class="content">
      <h3>{{ property.title }}</h3> <!-- Objective 4 -->
      <p class="meta">{{ property.location }} • {{ property.type }}</p> <!-- Objective 4 -->
      <p class="price">R{{ property.price }}/night</p> <!-- Objective 4 -->
    </div>
  </div>
</template>

<style scoped>
.card { background: white; border-radius: 16px; overflow: hidden; box-shadow: 0 4px 12px rgba(0,0,0,0.07); transition: transform 0.2s, box-shadow 0.2s; }
.card:hover { transform: translateY(-5px); box-shadow: 0 8px 20px rgba(0,0,0,0.1); }
.unavailable { opacity: 0.65; } /* Objective 5 */
.img-wrap { position: relative; }
img { width: 100%; height: 200px; object-fit: cover; display: block; }
.badge { position: absolute; top: 12px; left: 12px; background: #ef4444; color: white; padding: 6px 10px; border-radius: 8px; font-size: 12px; font-weight: 700; text-transform: uppercase; }
.fav { position: absolute; top: 12px; right: 12px; background: rgba(255,255,255,0.95); border: none; font-size: 22px; line-height: 1; border-radius: 50%; width: 40px; height: 40px; cursor: pointer; }
.content { padding: 18px; }
h3 { margin: 0 0 6px; font-size: 1.1rem; }
.meta { color: #64748b; margin: 0 0 10px; font-size: 14px; }
.price { font-weight: 800; color: #0f172a; margin: 0; font-size: 1.25rem; }
</style>