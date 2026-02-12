<script setup>
defineProps({
    title: String,
    id: Number,
    body: String, 
    colorText: String 
});

const emit = defineEmits(['cambiarfav']) 
</script>

<template>
    <div class="card mb-3">
        <div class="card-body">
            <h5 class="card-title" :class="`text-${colorText || 'primary'}`">
                {{id}} - {{ title }}
            </h5>
            
            <p>{{ body || "Sin descripción" }}</p>
            
            <button 
                @click="$emit('cambiarfav', title)"
                class="btn btn-outline-primary">
                Favorito
            </button>
        </div>
    </div>
</template>