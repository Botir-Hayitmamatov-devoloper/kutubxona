<template>
  <div class="admin">

    <h1>🛠 Admin Panel</h1>

    <!-- FORM -->
    <div class="form">

      <input v-model="title" placeholder="Kitob nomi" />
      <input v-model="author" placeholder="Muallif" />

      <button @click="addBook">➕ Qo‘shish</button>

    </div>

    <!-- LIST -->
    <div class="list">

      <div v-for="(book, index) in books" :key="index" class="card">

        <h3>{{ book.title }}</h3>
        <p>{{ book.author }}</p>

        <button @click="deleteBook(index)">❌ O‘chirish</button>

      </div>

    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue'

// inputlar
const title = ref('')
const author = ref('')

// kitoblar ro‘yxati
const books = ref([
  { title: 'Atomic Habits', author: 'James Clear' },
  { title: 'Clean Code', author: 'Robert Martin' },
  { title: 'Rich Dad Poor Dad', author: 'Robert Kiyosaki' }
])

// qo‘shish funksiyasi
function addBook() {
  if (title.value && author.value) {
    books.value.push({
      title: title.value,
      author: author.value
    })

    title.value = ''
    author.value = ''
  }
}

// o‘chirish funksiyasi
function deleteBook(index) {
  books.value.splice(index, 1)
}
</script>

<style scoped>
.admin{
  padding:40px;
  color:white;
}

h1{
  margin-bottom:20px;
}

/* form */
.form{
  display:flex;
  gap:10px;
  margin-bottom:20px;
}

input{
  padding:10px;
  border:none;
  border-radius:6px;
  outline:none;
}

button{
  padding:10px 15px;
  background:#2563eb;
  border:none;
  color:white;
  border-radius:6px;
  cursor:pointer;
  transition:0.3s;
}

button:hover{
  background:#1d4ed8;
}

/* list */
.list{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:20px;
}

.card{
  background:#1e293b;
  padding:20px;
  border-radius:10px;
}
</style>