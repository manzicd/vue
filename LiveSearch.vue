<template>
  <div class="search-container">
    <input
      type="text"
      v-model="query"
      placeholder="Search products..."
    />

    <ul ref="dropdown" v-if="filteredProducts.length">
      <li v-for="product in filteredProducts" :key="product">
        {{ product }}
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, computed, onUpdated } from 'vue'

// Search input
const query = ref('')

// Dropdown reference (for measuring height)
const dropdown = ref(null)

// Sample product list
const products = ref([
  'Laptop',
  'Phone',
  'Tablet',
  'Headphones',
  'Keyboard',
  'Mouse',
  'Smart Watch'
])

// Live filtered results
const filteredProducts = computed(() => {
  return products.value.filter(product =>
    product.toLowerCase().includes(query.value.toLowerCase())
  )
})

// Post-render action
onUpdated(() => {
  console.log('Filtered Results:', filteredProducts.value)

  if (dropdown.value) {
    console.log('Dropdown Height:', dropdown.value.offsetHeight + 'px')
  }
})
</script>

<style scoped>
.search-container {
  width: 300px;
  margin: 40px auto;
}

input {
  width: 100%;
  padding: 8px;
}

ul {
  border: 1px solid #ccc;
  margin-top: 5px;
  padding: 0;
}

li {
  list-style: none;
  padding: 8px;
  border-bottom: 1px solid #eee;
}
</style>