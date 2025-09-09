<template>
  <nav class="navbar navbar-expand-lg navbar-light bg-light">
    <div class="container-fluid">
  <a class="navbar-brand fw-bold text-primary" href="#">Marketify</a>
      <div class="d-flex">
        <span class="badge bg-primary">السلة: {{ cartCount }}</span>
      </div>
    </div>
  </nav>
</template>

<script setup>
defineProps({
  cartCount: Number
})
</script>

<style scoped>
</style>
