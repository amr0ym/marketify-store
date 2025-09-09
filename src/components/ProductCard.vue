<template>
  <div class="card h-100">
    <img :src="product.image" class="card-img-top" :alt="product.name" v-bind:class="{ 'out-of-stock': !product.inStock }">
    <div class="card-body">
      <h5 class="card-title">{{ product.name }}</h5>
      <p class="card-text">{{ product.description }}</p>
      <div class="mb-2">
        <span v-if="!product.inStock" class="out-of-stock">غير متوفر</span>
        <span v-else-if="product.inStock && product.price > 1000" class="limited-stock">كمية محدودة</span>
        <span v-else class="in-stock">متوفر</span>
      </div>
      <div class="mb-2">السعر: {{ product.price }}$</div>
      <button class="btn btn-success w-100" :disabled="!product.inStock" @click="$emit('add-to-cart', product)">إضافة للسلة</button>
    </div>
  </div>
</template>

<script setup>
defineProps({
  product: Object
})
</script>

<style scoped>
.out-of-stock {
  color: grey;
}
.in-stock {
  color: green;
}
.limited-stock {
  color: orange;
}
</style>
