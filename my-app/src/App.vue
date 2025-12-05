<script setup>
import { ref, reactive } from 'vue';

// const title = ref('인셉션');
// const year = ref(2010);
// const category = ref('SF'); 

const movies = ref([
  { id:1, title: '인셉션', year: 2010, category: 'SF' },
  { id:2, title: '타이타닉', year: 1997, category: '로맨스' },
  { id:3, title: '서울의 봄', year: 2023, category: '역사' }
]);

</script>

<template>
  <h1>영화 정보</h1>

  <ul class="movie-list">
    <li v-for="movie in movies" :key="movie.id">
      <strong>{{ movie.title }}</strong>
      ({{ movie.year }}년, {{ movie.category }})
    </li>
  </ul>
</template>

<style scoped>
h1 {
  text-align: center;
  margin-bottom: 20px;
  color: #42b883;
}

.input-box {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
}

.input-box input {
  padding: 6px;
  border: 1px solid #ccc;
  border-radius: 6px;
}

button {
  padding: 6px 12px;
  border: none;
  background: #42b883;
  color: white;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
}

button:hover {
  background: #389d6f;
}
.movie-list {
  list-style: none;
  padding: 0;
}

.movie-list li {
  display: flex;
  align-items: center;
  margin: 8px 0;
  padding: 8px;
  background: #f4f4f4;
  border-radius: 6px;
}

</style>

