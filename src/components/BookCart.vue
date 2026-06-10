<template>
  <div class="card">
    <h3>{{ title }}</h3>
    <p>{{ author }}</p>
  </div>
</template>

<script setup>
defineProps({
  title:String,
  author:String
})
</script>

<style scoped>
.card{
  background:#1e293b;
  padding:20px;
  border-radius:10px;
}
</style>