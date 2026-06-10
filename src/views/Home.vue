<template>
  <div class="cards">

    <div class="card">
      <h2>📚 Yangi Kitoblar</h2>
      <p>So'nggi qo'shilgan kitoblar.</p>
    </div>

    <div class="card">
      <h2>🔥 Mashhur Kitoblar</h2>
      <p>Eng ko'p o'qilgan kitoblar.</p>
    </div>

    <div class="card">
      <h2>✍ Mualliflar</h2>
      <p>Mashhur yozuvchilar.</p>
    </div>

    <div class="card">
      <h2>🏷 Janrlar</h2>
      <p>Barcha kategoriyalar.</p>
    </div>

    <div class="card">
      <h2>⭐ Tavsiya Etilgan</h2>
      <p>Administrator tavsiyalari.</p>
    </div>

    <div class="card">
      <h2>📰 Yangiliklar</h2>
      <p>So'nggi yangiliklar.</p>
    </div>

  </div>
</template>

<style scoped>
.cards{
  width:90%;
  margin:40px auto;

  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:25px;
}

.card{
  background:#1e293b;
  min-height:250px;
  padding:25px;
  border-radius:12px;
  transition:.3s;
}

.card:hover{
  transform:translateY(-8px);
  box-shadow:0 0 20px #2563eb;
}

.card h2{
  text-align:center;
  margin-bottom:20px;
}
</style>