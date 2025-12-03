<template>
  <header class="header">
    <div class="container">
      <div class="logo">
        <h1>🍳 Cooking Masterclass</h1>
        <p class="subtitle">Checkout Prototype</p>
      </div>
      <div class="cart-info">
        <div class="cart-display">
          <span class="cart-icon">🛒</span>
          <span class="cart-text">Cart: {{ cartItemCount }} item{{ cartItemCount !== 1 ? 's' : '' }}</span>
        </div>
        <button 
          class="btn-clear-cart" 
          @click="$emit('clear-cart')" 
          v-if="cartItemCount > 0"
          title="Clear all items"
        >
          Clear Cart
        </button>
      </div>
    </div>
  </header>
</template>

<script>
export default {
  name: 'AppHeader',
  props: {
    cartItemCount: {
      type: Number,
      default: 0
    }
  }
}
</script>

<style scoped>
.header {
  background: linear-gradient(135deg, #000000, #716b69);
  color: white;
  padding: 1rem 0;
  box-shadow: 0 2px 10px rgb(26, 26, 26);
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo h1 {
  margin: 0;
  font-size: 1.8rem;
  font-weight: 700;
}

.subtitle {
  margin: 0;
  font-size: 0.9rem;
  opacity: 0.9;
}

.cart-info {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.cart-display {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 1.1rem;
}

.cart-icon {
  font-size: 1.5rem;
}

.cart-text {
  font-weight: 600;
}

.btn-clear-cart {
  background: rgba(255,255,255,0.2);
  color: white;
  border: 2px solid rgba(255,255,255,0.3);
  padding: 0.5rem 1rem;
  border-radius: 25px;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.3s ease;
}

.btn-clear-cart:hover {
  background: rgba(255,255,255,0.3);
  transform: translateY(-2px);
}

@media (max-width: 768px) {
  .logo h1 {
    font-size: 1.4rem;
  }
  
  .cart-display {
    font-size: 1rem;
  }
}
</style>