<script setup>
import { ref, onMounted } from 'vue'

// tempat menyimpan data
const posts = ref([])

// status loading
const loading = ref(true)

// fungsi ambil data dari API
const fetchPosts = async () => {
  try {
    const response = await fetch('https://jsonplaceholder.typicode.com/users')
    const data = await response.json()
    posts.value = data
  } catch (error) {
    console.log('Terjadi error:', error)
  } finally {
    loading.value = false
  }
}

// dijalankan saat halaman pertama kali dibuka
onMounted(() => {
  fetchPosts()
})
</script>

<template>
  <div>
    <h1>Data Posts</h1>

    <!-- jika masih loading -->
    <p v-if="loading">Loading...</p>

    <!-- jika data sudah ada -->
    <ul v-else>
      <li v-for="post in posts" :key="post.id">
        <h3>{{ post.name }}</h3>
       <p>{{ post.email }}</p> 
      </li>
    </ul>
  </div>
</template>