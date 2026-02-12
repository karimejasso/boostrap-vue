<script setup>
import { ref, computed } from 'vue';

import PaginatePosts from './components/PaginatePosts.vue';
import BlogPost from './components/BlogPost.vue';
import LoadingSpinners from './components/LoadingSpinners.vue';

const posts = ref([]);
const pxp = ref(10);
const inicio = ref(0);
const fin = ref(10); 
const loading = ref(true); 

const fav = ref("");

const cambiarFa = (title) => { 
    fav.value = title;
};

const next = () => {
    inicio.value = inicio.value + pxp.value;
    fin.value = fin.value + pxp.value;
};

const prev = () => {
    if (inicio.value > 0) {
        inicio.value = inicio.value - pxp.value;
        fin.value = fin.value - pxp.value;
    }
};

fetch("https://jsonplaceholder.typicode.com/posts")
    .then((res) => res.json()) 
    .then((data) => {
        posts.value = data;
    })
    .finally(() => {
      setTimeout(() => {
          loading.value = false; 
      }, 500);
    });
</script>

<template>
    <LoadingSpinners v-if="loading" />
    
    <div class="container" v-else>
        <h1 class="mt-5">APP</h1>
        <h2 class="mb-4">MIS POST FAV: <span class="text-primary">{{ fav }}</span></h2>

        <PaginatePosts  
            @next="next" 
            @prev="prev" 
            :inicio="inicio" 
            :fin="fin" 
            :total="posts.length"
            class="mb-4"
        />

        <BlogPost
            v-for="post in posts.slice(inicio, fin)"
            :key="post.id"
            :title="post.title"
            :id="post.id"
            :body="post.body"
            @cambiarFav="cambiarFa" 
            class="mb-3"
        ></BlogPost>
    </div>
</template>