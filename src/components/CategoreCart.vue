<template>
  <div class="category-card">
    <h3>{{ name }}</h3>
  </div>
</template>

<script setup>
defineProps({
  name: String
})
</script>

<style scoped>
.category-card{
  background:#1e293b;
  padding:20px;
  border-radius:10px;
  text-align:center;
  cursor:pointer;
  transition:.3s;
}

.category-card:hover{
  background:#2563eb;
}
</style>