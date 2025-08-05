<template>
    <div>
        <h1>Tools (Server-side geladen)</h1>
        <div v-if="pending">Lade Daten...</div>
        <div v-else-if="error">Fehler: {{ error }}</div>
        <div v-else>
            <div v-for="tool in data?.tools" :key="tool.id" class="tool-card">
                <h3>{{ tool.name }}</h3>
                <p><strong>Kategorie:</strong> {{ tool.category }}</p>
                <p>{{ tool.description }}</p>
            </div>
        </div>
    </div>
</template>

<script setup>
    const { data, pending, error } = await $fetch("/data/tools.json");
</script>
