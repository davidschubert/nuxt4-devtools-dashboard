<script setup>
    const route = useRoute();
</script>

<template>
    <div>
        <h1>Tool: {{ route.params.slug }}</h1>
        <p>Hier könnten Details zu diesem Tool stehen.</p>
    </div>
</template>

<style></style>
