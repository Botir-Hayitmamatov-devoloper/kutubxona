<template>
  <nav class="navbar">
    <h2>📚 Kutubxona</h2>

    <ul>
      <li><router-link to="/">Bosh sahifa</router-link></li>
      <li><router-link to="/books">Kitoblar</router-link></li>
      <li><router-link to="/authors">Mualliflar</router-link></li>
      <li><router-link to="/about">Biz haqimizda</router-link></li>
    </ul>
  </nav>
</template>

<style scoped>
.navbar{
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:20px;
  background:#111827;
  color:white;
}

ul{
  display:flex;
  gap:20px;
  list-style:none;
}

a{
  color:white;
  text-decoration:none;
}
</style>