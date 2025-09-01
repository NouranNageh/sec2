<template>
  <div class="mt-5">
    <h3 class="mb-4">
      <i class="fas fa-shopping-cart"></i>
      Shopping Cart
    </h3>
    
    <!-- Empty Cart Message -->
    <div v-if="cart.length === 0" class="alert alert-info">
      <i class="fas fa-info-circle"></i>
      Your cart is empty. Start adding some products!
    </div>
    
    <!-- Cart Items -->
    <div v-else>
      <div class="row">
        <div class="col-md-8">
          <div class="card">
            <div class="card-body">
              <div 
                v-for="(item, index) in cart" 
                :key="index"
                class="d-flex align-items-center border-bottom py-3"
                :class="{ 'border-bottom-0': index === cart.length - 1 }"
              >
                <!-- Product Image -->
                <img 
                  :src="item.image" 
                  :alt="item.name"
                  class="cart-item-image me-3"
                  style="width: 80px; height: 80px; object-fit: cover; border-radius: 8px;"
                >
                
                <!-- Product Info -->
                <div class="flex-grow-1">
                  <h6 class="mb-1" v-text="item.name"></h6>
                  <p class="text-muted mb-0 small" v-text="item.description"></p>
                </div>
                
                <!-- Price -->
                <div class="me-3">
                  <strong class="text-success">${{ item.price }}</strong>
                </div>
                
                <!-- Remove Button -->
                <button 
                  @click="$emit('remove-from-cart', index)"
                  class="btn btn-outline-danger btn-sm"
                  title="Remove from cart"
                >
                  <i class="fas fa-trash"></i>
                </button>
              </div>
            </div>
          </div>
        </div>
        
        <!-- Cart Summary -->
        <div class="col-md-4">
          <div class="card">
            <div class="card-header bg-primary text-white">
              <h5 class="mb-0">
                <i class="fas fa-calculator"></i>
                Order Summary
              </h5>
            </div>
            <div class="card-body">
              <div class="d-flex justify-content-between mb-2">
                <span>Items Count:</span>
                <strong>{{ cart.length }}</strong>
              </div>
              
              <div class="d-flex justify-content-between mb-3">
                <span>Total Price:</span>
                <strong class="text-success">${{ totalPrice }}</strong>
              </div>
              
              <hr>
              
              <button class="btn btn-success w-100">
                <i class="fas fa-credit-card"></i>
                Checkout
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Cart',
  props: {
    cart: {
      type: Array,
      required: true,
      default: () => []
    },
    totalPrice: {
      type: Number,
      required: true,
      default: 0
    }
  },
  
  emits: ['remove-from-cart']
}
</script>

<style scoped>
.cart-item-image {
  transition: transform 0.2s;
}

.cart-item-image:hover {
  transform: scale(1.1);
}

.card-header {
  border-bottom: 2px solid rgba(255,255,255,0.2);
}

.btn-outline-danger:hover {
  transform: scale(1.05);
}

.border-bottom:last-child {
  border-bottom: none !important;
}
</style>