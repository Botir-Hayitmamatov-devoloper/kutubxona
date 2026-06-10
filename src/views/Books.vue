<template>
  <div class="page">
    <h1>Kitoblar</h1>

    <div class="list">
      <div class="book">Atomic Habits</div>
      <div class="book">Clean Code</div>
      <div class="book">Rich Dad Poor Dad</div>
      <div class="book">O'tkan Kunlar</div>
    </div>
  </div>
</template>

<style scoped>
.page{
  padding:40px;
  color:white;
}

.list{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:20px;
}

.book{
  background:#1e293b;
  padding:20px;
  border-radius:10px;
}
</style>