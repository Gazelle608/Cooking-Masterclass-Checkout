<template>
  <div class="cart-item" :class="{ removing: isRemoving }">
    <div class="item-image">
      <img :src="item.image" :alt="item.title" />
    </div>
    
    <div class="item-details">
      <h4 class="item-title">{{ item.title }}</h4>
      <p class="item-chef">By Chef {{ item.chef }}</p>
      <div class="item-price">R{{ formatPrice(item.price) }}</div>
    </div>
    
    <div class="item-controls">
      <div class="quantity-controls">
        <button class="btn-qty" @click="decreaseQuantity">−</button>
        <span class="quantity">{{ item.quantity }}</span>
        <button class="btn-qty" @click="increaseQuantity">+</button>
      </div>
      
      <div class="item-total">
        R{{ formatPrice(item.price * item.quantity) }}
      </div>
      
      <button class="btn-remove" @click="removeItem" title="Remove item">
        🗑️
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CartItem',
  props: {
    item: {
      type: Object,
      required: true
    }
  },
  emits: ['update-quantity', 'remove'],
  data() {
    return {
      isRemoving: false
    }
  },
  methods: {
    formatPrice(price) {
      return price.toFixed(2).replace(/\B(?=(\d{3})+(?!\d))/g, ",");
    },
    increaseQuantity() {
      this.$emit('update-quantity', { id: this.item.id, change: 1 });
    },
    decreaseQuantity() {
      if (this.item.quantity > 1) {
        this.$emit('update-quantity', { id: this.item.id, change: -1 });
      } else {
        this.removeItem();
      }
    },
    removeItem() {
      this.isRemoving = true;
      setTimeout(() => {
        this.$emit('remove', this.item.id);
      }, 300);
    }
  }
}
</script>

<style scoped>
.cart-item {
  display: grid;
  grid-template-columns: 80px 1fr auto;
  gap: 1rem;
  padding: 1rem;
  border-bottom: 1px solid #eee;
  align-items: center;
  transition: all 0.3s ease;
}

.cart-item.removing {
  opacity: 0;
  transform: translateX(-20px);
}

.item-image {
  width: 80px;
  height: 80px;
  border-radius: 8px;
  overflow: hidden;
}

.item-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.item-details {
  flex: 1;
}

.item-title {
  margin: 0 0 0.3rem 0;
  font-size: 1rem;
  font-weight: 600;
  color: #2c3e50;
}

.item-chef {
  margin: 0 0 0.5rem 0;
  color: #7f8c8d;
  font-size: 0.85rem;
}

.item-price {
  font-weight: bold;
  color: #e67e22;
}

.item-controls {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.5rem;
}

.quantity-controls {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.btn-qty {
  background: #3498db;
  color: white;
  border: none;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  cursor: pointer;
  font-weight: bold;
  font-size: 1.2rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s ease;
}

.btn-qty:hover {
  background: #2980b9;
  transform: scale(1.1);
}

.quantity {
  min-width: 20px;
  text-align: center;
  font-weight: bold;
}

.item-total {
  font-size: 1.1rem;
  font-weight: bold;
  color: #2c3e50;
}

.btn-remove {
  background: #e74c3c;
  color: white;
  border: none;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 1rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
}

.btn-remove:hover {
  background: #c0392b;
  transform: scale(1.1);
}

@media (max-width: 768px) {
  .cart-item {
    grid-template-columns: 60px 1fr;
    grid-template-rows: auto auto;
    gap: 0.5rem;
  }
  
  .item-controls {
    grid-column: 1 / -1;
    flex-direction: row;
    justify-content: space-between;
    width: 100%;
  }
  
  .item-image {
    width: 60px;
    height: 60px;
  }
}
</style>