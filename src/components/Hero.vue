<template>
  <div class="cards">

    <router-link to="/books" class="card">📚 Kitoblar</router-link>

    <router-link to="/authors" class="card">✍ Mualliflar</router-link>

    <router-link to="/books" class="card">🔥 Mashhur Kitoblar</router-link>

    <router-link to="/about" class="card">ℹ Kutubxona haqida</router-link>

  </div>
</template>

<style scoped>
.cards{
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:20px;
  padding:40px;
}

.card{
  background:#1e293b;
  padding:40px;
  color:white;
  text-decoration:none;
  border-radius:10px;
  text-align:center;
  transition:0.3s;
}

.card:hover{
  background:#2563eb;
}
</style>