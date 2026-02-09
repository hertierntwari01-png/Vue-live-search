<template>
  <div class="container">
    <h2>Live Product Search</h2>

    <input
      type="text"
      v-model="search"
      placeholder="Search product..."
      class="search-input"
    />

    <ul ref="dropdown" class="result-list">
      <li v-for="product in filteredProducts" :key="product">
        {{ product }}
      </li>

      <li v-if="filteredProducts.length === 0">
        No results found
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, computed, onUpdated } from "vue";

// search input value
const search = ref("");

// product list
const products = ref([
  "Apple",
  "Banana",
  "Orange",
  "Mango",
  "Pineapple",
  "Grapes",
  "Strawberry"
]);

// reference to dropdown
const dropdown = ref(null);

// live filtered products
const filteredProducts = computed(() => {
  return products.value.filter(product =>
    product.toLowerCase().includes(search.value.toLowerCase())
  );
});

// lifecycle hook (POST-RENDER)
onUpdated(() => {
  console.log("Filtered results:", filteredProducts.value);

  if (dropdown.value) {
    console.log("Dropdown height:", dropdown.value.offsetHeight);
  }
});
</script>

<style>
.container {
  width: 300px;
  margin: 50px auto;
  font-family: Arial, sans-serif;
}

.search-input {
  width: 100%;
  padding: 10px;
  margin-bottom: 8px;
  font-size: 16px;
}

.result-list {
  list-style: none;
  padding: 0;
  border: 1px solid #ddd;
  max-height: 200px;
  overflow-y: auto;
}

.result-list li {
  padding: 8px;
  border-bottom: 1px solid #eee;
}

.result-list li:last-child {
  border-bottom: none;
}
</style>
