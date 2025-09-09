
<script setup>
import { ref, computed } from 'vue';
import Navbar from './components/Navbar.vue';
import ProductCard from './components/ProductCard.vue';

const products = ref([
  {
    id: 1,
    name: 'Laptop',
    price: 1200,
    inStock: true,
    description: 'High performance laptop',
    image: 'https://via.placeholder.com/150'
  },
  {
    id: 2,
    name: 'Headphones',
    price: 200,
    inStock: false,
    description: 'Noise cancelling headphones',
    image: 'https://via.placeholder.com/150'
  },
  {
    id: 3,
    name: 'Smartphone',
    price: 800,
    inStock: true,
    description: 'Latest model smartphone',
    image: 'https://via.placeholder.com/150'
  },
  {
    id: 4,
    name: 'Keyboard',
    price: 100,
    inStock: true,
    description: 'Mechanical keyboard',
    image: 'https://via.placeholder.com/150'
  },
  {
    id: 5,
    name: 'Mouse',
    price: 50,
    inStock: false,
    description: 'Wireless mouse',
    image: 'https://via.placeholder.com/150'
  }
]);

const cart = ref([]);
const cartCount = ref(0);
const showProducts = ref(true);
const discount = ref(10);

function addToCart(product) {
  cart.value.push(product);
  cartCount.value++;
  alert('تمت إضافة المنتج إلى السلة');
}

function removeFromCart(index) {
  cart.value.splice(index, 1);
  cartCount.value--;
}

const totalPrice = computed(() => {
  return cart.value.reduce((sum, p) => sum + p.price, 0);
});
</script>

<template>
  <Navbar :cartCount="cartCount" />
  <div class="container py-5">
    <div class="d-flex justify-content-between align-items-center mb-4">
      <h2 class="fw-bold text-secondary">منتجاتنا المختارة</h2>
      <button class="btn btn-outline-primary px-4" @click="showProducts = !showProducts">{{ showProducts ? 'إخفاء' : 'عرض' }} المنتجات</button>
    </div>
    <div v-show="showProducts">
      <div v-if="products.length === 0" class="alert alert-warning text-center">لا توجد منتجات متاحة</div>
      <div v-else class="row g-4">
        <div class="col-md-4" v-for="product in products" :key="product.id">
          <ProductCard :product="product" @add-to-cart="addToCart" />
        </div>
      </div>
      <div v-if="discount > 0" class="alert alert-success mt-4 text-center">خصم {{ discount }}% على بعض المنتجات</div>
    </div>
    <div class="mt-5 p-4 bg-light rounded-3 shadow-sm">
      <h3 class="mb-3 text-primary">سلة التسوق</h3>
      <ul class="list-group mb-3">
        <li v-for="(item, idx) in cart" :key="idx" class="list-group-item d-flex justify-content-between align-items-center">
          <span>{{ item.name }} - {{ item.price }}$</span>
          <button class="btn btn-danger btn-sm px-3" @click="removeFromCart(idx)">حذف</button>
        </li>
      </ul>
      <div class="fs-5 fw-bold">الإجمالي: <span class="text-success">{{ totalPrice }}$</span></div>
    </div>
  </div>
</template>

<style scoped>
</style>
