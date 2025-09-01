<template>
  <div class="card h-100" :class="stockClass">
    <!-- Product Image -->
    <img 
      :src="product.image" 
      :alt="product.name"
      class="card-img-top product-image"
      style="height: 200px; object-fit: cover;"
    >
    
    <div class="card-body d-flex flex-column">
      <!-- Product Name -->
      <h5 class="card-title" v-text="product.name"></h5>
      
      <!-- Product Description -->
      <p class="card-text flex-grow-1" v-text="product.description"></p>
      
      <!-- Product Price -->
      <p class="card-text">
        <strong class="text-success">{{ product.price }} جنيه</strong>
      </p>
      
      <!-- Stock Status -->
      <div class="mb-2">
        <!-- In Stock -->
        <span 
          v-if="product.inStock === true" 
          class="badge bg-success in-stock"
        >
          In Stock
        </span>
        
        <!-- Limited Stock -->
        <span 
          v-else-if="typeof product.inStock === 'number' && product.inStock > 0" 
          class="badge bg-warning limited-stock"
        >
          Only {{ product.inStock }} left
        </span>
        
        <!-- Out of Stock -->
        <span 
          v-else 
          class="badge bg-danger out-of-stock"
        >
          Out of Stock
        </span>
      </div>
      
      <!-- Add to Cart Button -->
      <button 
        @click="$emit('add-to-cart', product)"
        class="btn btn-primary mt-auto"
        :disabled="!isAvailable"
      >
        <i class="fas fa-cart-plus"></i>
        {{ isAvailable ? 'Add to Cart' : 'Out of Stock' }}
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ProductCard',
  props: {
    product: {
      type: Object,
      required: true
    }
  },
  
  computed: {
    // Check if product is available
    isAvailable() {
      return this.product.inStock === true || 
             (typeof this.product.inStock === 'number' && this.product.inStock > 0)
    },
    
    // Dynamic class based on stock status
    stockClass() {
      if (this.product.inStock === true) {
        return 'border-success'
      } else if (typeof this.product.inStock === 'number' && this.product.inStock > 0) {
        return 'border-warning'
      } else {
        return 'border-danger opacity-75'
      }
    }
  },
  
  emits: ['add-to-cart']
}
</script>

<style scoped>
.card {
  transition: transform 0.2s, box-shadow 0.2s;
  border-width: 2px;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.15);
}

.product-image {
  transition: transform 0.3s;
}

.product-image:hover {
  transform: scale(1.05);
}

/* Stock Status Colors */
.in-stock {
  color: green;
}

.limited-stock {
  color: orange;
}

.out-of-stock {
  color: grey;
}

/* Disabled state for out of stock */
.opacity-75 {
  opacity: 0.75;
}

.opacity-75 .card-img-top {
  filter: grayscale(50%);
}

.btn:disabled {
  cursor: not-allowed;
}
</style>