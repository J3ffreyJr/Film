<template>
  <div>
    <h1>Pesquisa de Filmes</h1>

    <!-- Inputs para busca -->
    <input v-model="searchQuery" placeholder="Pesquisar por título" @keyup.enter="fetchMovies" />
    <input v-model.number="filterYear" placeholder="Ano (opcional)" type="number" />
    <button @click="fetchMovies">Buscar</button>

    <!-- Lista de filmes filtrada -->
    <ul>
      <li v-for="movie in filteredMovies" :key="movie.id" @click="fetchMovieDetails(movie.id)">
        {{ movie.title }} ({{ movie.year }})
      </li>
    </ul>

    <!-- Detalhes do filme selecionado -->
    <div v-if="selectedMovie" class="details">
      <h2>{{ selectedMovie.title }}</h2>
      <p><strong>Ano:</strong> {{ selectedMovie.year }}</p>
      <p><strong>Gênero:</strong> {{ selectedMovie.genres.join(', ') }}</p>
      <p><strong>Elenco:</strong> {{ selectedMovie.cast.join(', ') }}</p>
      <p><strong>Sinopse:</strong> {{ selectedMovie.plot }}</p>
      <button @click="selectedMovie = null">Fechar</button>
    </div>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  data() {
    return {
      baseUrl: 'https://imdb-api.projects.thetuhin.com', // API endpoint do repositório
      searchQuery: 'Avengers',
      filterYear: null,
      movies: [],
      selectedMovie: null,
    };
  },
  computed: {
    filteredMovies() {
      if (!this.filterYear) return this.movies;
      // Filtro local pelo ano
      return this.movies.filter(movie => movie.year == this.filterYear);
    },
  },
  methods: {
    async fetchMovies() {
      if (!this.searchQuery) return;
      try {
        const response = await axios.get(`${this.baseUrl}/search`, {
          params: { query: this.searchQuery },
        });
        this.movies = response.data.results || [];
        this.selectedMovie = null;
      } catch (error) {
        console.error('Erro ao buscar filmes:', error);
      }
    },
    async fetchMovieDetails(imdbId) {
      try {
        const response = await axios.get(`${this.baseUrl}/title/${imdbId}`);
        this.selectedMovie = response.data;
      } catch (error) {
        console.error('Erro ao buscar detalhes do filme:', error);
      }
    },
  },
  mounted() {
    // Busca inicial
    this.fetchMovies();
  },
};
</script>

<style>
li {
  cursor: pointer;
  margin-bottom: 0.5em;
}
li:hover {
  color: blue;
}
.details {
  margin-top: 1em;
  border-top: 1px solid #ccc;
  padding-top: 1em;
}
</style>
