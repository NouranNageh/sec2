<template>
  <div id="app">
    <!-- Navbar Component -->
    <Navbar :cartCount="cartCount" />
    
    <div class="container mt-4">
      <!-- Discount Message (v-if) -->
      <div v-if="discount > 0" class="alert alert-success">
        🎉 {{ discount }}% Discount on all products!
      </div>
      
      <!-- Toggle Products Button -->
      <div class="row mb-4">
        <div class="col">
          <button @click="showProducts = !showProducts" class="btn btn-primary">
            {{ showProducts ? 'Hide Products' : 'Show Products' }}
          </button>
        </div>
      </div>
      
      <!-- Products Section (v-show) -->
      <div v-show="showProducts">
        <h2 class="mb-4">Available Products</h2>
        
        <!-- No Products Message -->
        <div v-if="products.length === 0" class="alert alert-warning">
          No products available at the moment
        </div>
        
        <!-- Products Grid -->
        <div v-else class="row">
          <div 
            v-for="product in products" 
            :key="product.id" 
            class="col-lg-4 col-md-6 mb-4"
          >
            <ProductCard 
              :product="product" 
              @add-to-cart="addToCart"
            />
          </div>
        </div>
      </div>
      
      <!-- Cart Section -->
      <Cart 
        :cart="cart" 
        :totalPrice="totalPrice"
        @remove-from-cart="removeFromCart" 
      />
    </div>
  </div>
</template>

<script>
import Navbar from './components/Navbar.vue'
import ProductCard from './components/ProductCard.vue'
import Cart from './components/Cart.vue'

export default {
  name: 'App',
  components: {
    Navbar,
    ProductCard,
    Cart
  },
  data() {
    return {
      // Products array
      products: [
        {
          id: 1,
          name: 'Dell Laptop',
          price: 15000,
          inStock: true,
          description: 'High performance laptop perfect for programming and design',
          image: 'https://images.unsplash.com/photo-1496181133206-80ce9b88a853?w=300&h=300&fit=crop'
        },
        {
          id: 2,
          name: 'iPhone 15',
          price: 25000,
          inStock: false,
          description: 'Latest iPhone with advanced features',
          image: 'https://images.unsplash.com/photo-1592750475338-74b7b21085ab?w=300&h=300&fit=crop'
        },
        {
          id: 3,
          name: 'AirPods',
          price: 3000,
          inStock: 5, // Limited stock
          description: 'Wireless earphones with high quality sound',
          image: 'https://images.unsplash.com/photo-1606220588913-b3aacb4d2f46?w=300&h=300&fit=crop'
        },
        {
          id: 4,
          name: 'Apple Watch',
          price: 8000,
          inStock: true,
          description: 'Smart watch for health and fitness tracking',
          image: 'https://images.unsplash.com/photo-1579586337278-3f436f25d4d6?w=300&h=300&fit=crop'
        },
        {
          id: 5,
          name: 'iPad',
          price: 12000,
          inStock: false,
          description: 'Perfect tablet for work and entertainment',
          image: 'https://images.unsplash.com/photo-1561154464-82e9adf32764?w=300&h=300&fit=crop'
        },
        {
          id: 6,
          name: 'Canon Camera',
          price: 18000,
          inStock: true,
          description: 'Professional camera for photography',
          image: 'https://images.unsplash.com/photo-1502920917128-1aa500764cbd?w=300&h=300&fit=crop'
        }
      ],
      
      // Reactive data
      cartCount: 0,
      showProducts: true,
      discount: 10,
      cart: []
    }
  },
  
  // Computed properties
  computed: {
    totalPrice() {
      return this.cart.reduce((total, product) => total + product.price, 0)
    }
  },
  
  // Methods
  methods: {
    addToCart(product) {
      this.cart.push(product)
      this.cartCount++
      alert(`${product.name} added to cart!`)
    },
    
    removeFromCart(index) {
      this.cart.splice(index, 1)
      this.cartCount--
    }
  }
}
</script>

<style>
#app {
  min-height: 100vh;
  background-color: #f8f9fa;
}

.fade-enter-active, .fade-leave-active {
  transition: opacity 0.5s;
}
.fade-enter, .fade-leave-to {
  opacity: 0;
}
</style>
