<script setup>

// Import dependencies
import { ref, onMounted } from "vue";
import { createMemoryHistory, createRouter } from 'vue-router'
import Detal from './components/Detal.vue'

// Variables
const articles = ref([]);
const routes = [

  { path: '/detal', component: Detal },
]
const router = createRouter({
  history: createMemoryHistory(),
  routes,
})

// Strapi Base URL
const STRAPI_URL = "http://localhost:1337" || import.meta.env.VITE_STRAPI_URL;

// Fetch articles
const getArticles = async () => {
  const response = await fetch(`${STRAPI_URL}/api/articles?populate=*`);
  const data = await response.json();
  articles.value = data.data;
};

// Format date
const formatDate = (date) => {
  const options = { year: "numeric", month: "2-digit", day: "2-digit" };
  return new Date(date).toLocaleDateString("en-US", options);
};

// Fetch articles on component mount
onMounted(() => {
  getArticles();
});
</script>

<template>
  <div class="p-6">
    <h1 class="text-4xl font-bold mb-8">Vue.js and Strapi Integration</h1>
    <div>
      <h2 class="text-2xl font-semibold mb-6">Articles</h2>
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">

          <article
              v-for="article in articles"
              :key="article.id"
              class="bg-white shadow-md rounded-lg overflow-hidden card"

          >
            <RouterLink to="/detal">
              <img
                  :src="STRAPI_URL + article.cover.url"
                  alt="Article Image"
                  class="w-full h-48 object-cover img-cont"
              />
            </RouterLink>

            <div class="p-4">
              <h3 class="text-lg font-bold mb-2">{{ article.title }}</h3>
              <p class="text-gray-600 mb-4">{{ article.content }}</p>
              <p class="text-sm text-gray-500">
                Published: {{ formatDate(article.publishedAt) }}
              </p>
            </div>
          </article>



      </div>
    </div>
  </div>
</template>

<style scoped>
header {
  line-height: 1.5;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}
.img-cont{
  max-width:100%;

}
.card{
  border: 2px solid black;
  max-width: 200px;
  margin-bottom: 20px;
  border-radius: 5px;
  box-shadow: 12px 12px 12px 0 rgba(0, 0, 0, 0.24);
  cursor: pointer;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }
}
</style>
