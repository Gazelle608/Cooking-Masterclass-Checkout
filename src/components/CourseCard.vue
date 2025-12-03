<template>
  <div class="course-card" :class="{ 'sold-out': !course.available }">
    <div class="card-image">
      <img :src="course.image" :alt="course.title" />
      <div v-if="!course.available" class="sold-out-badge">Sold Out</div>
      <div class="level-badge" :class="course.level.toLowerCase()">
        {{ course.level }}
      </div>
    </div>
    
    <div class="card-content">
      <h3 class="course-title">{{ course.title }}</h3>
      <p class="chef-name">By Chef {{ course.chef }}</p>
      <p class="course-description">{{ course.description }}</p>
      
      <div class="course-details">
        <span class="price">R{{ formatPrice(course.price) }}</span>
        <div class="cart-controls">
          <button 
            class="btn-add-to-cart" 
            @click="addToCart"
            :disabled="!course.available || isInCart"
          >
            {{ isInCart ? 'Added ✓' : 'Add to Cart' }}
          </button>
          <div v-if="isInCart" class="quantity-controls">
            <button class="btn-qty" @click="decreaseQuantity">−</button>
            <span class="quantity">{{ cartQuantity }}</span>
            <button class="btn-qty" @click="increaseQuantity">+</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CourseCard',
  props: {
    course: {
      type: Object,
      required: true
    },
    cartItems: {
      type: Array,
      default: () => []
    }
  },
  emits: ['add-to-cart', 'update-quantity', 'remove-from-cart'],
  computed: {
    isInCart() {
      return this.cartItems.some(item => item.id === this.course.id);
    },
    cartQuantity() {
      const item = this.cartItems.find(item => item.id === this.course.id);
      return item ? item.quantity : 0;
    }
  },
  methods: {
    formatPrice(price) {
      return price.toFixed(2).replace(/\B(?=(\d{3})+(?!\d))/g, ",");
    },
    addToCart() {
      if (this.course.available && !this.isInCart) {
        this.$emit('add-to-cart', this.course);
      }
    },
    increaseQuantity() {
      this.$emit('update-quantity', { id: this.course.id, change: 1 });
    },
    decreaseQuantity() {
      if (this.cartQuantity === 1) {
        this.$emit('remove-from-cart', this.course.id);
      } else {
        this.$emit('update-quantity', { id: this.course.id, change: -1 });
      }
    }
  }
}
</script>

<style scoped>
.course-card {
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  transition: all 0.3s ease;
  position: relative;
  animation: fadeIn 0.5s ease;
}

.course-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 15px rgba(0, 0, 0, 0.15);
}

.course-card.sold-out {
  opacity: 0.7;
}

.card-image {
  position: relative;
  height: 200px;
  overflow: hidden;
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.course-card:hover .card-image img {
  transform: scale(1.05);
}

.sold-out-badge {
  position: absolute;
  top: 1rem;
  left: 1rem;
  background: #e74c3c;
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: bold;
}

.level-badge {
  position: absolute;
  top: 1rem;
  right: 1rem;
  padding: 0.4rem 0.8rem;
  border-radius: 15px;
  font-size: 0.7rem;
  font-weight: bold;
  color: white;
}

.level-badge.beginner {
  background: #27ae60;
}

.level-badge.intermediate {
  background: #f39c12;
}

.level-badge.advanced {
  background: #e74c3c;
}

.card-content {
  padding: 1.5rem;
}

.course-title {
  margin: 0 0 0.5rem 0;
  font-size: 1.2rem;
  font-weight: 600;
  color: #2c3e50;
}

.chef-name {
  margin: 0 0 0.5rem 0;
  color: #7f8c8d;
  font-size: 0.9rem;
}

.course-description {
  margin: 0 0 1rem 0;
  color: #666;
  font-size: 0.85rem;
  line-height: 1.4;
}

.course-details {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.price {
  font-size: 1.4rem;
  font-weight: bold;
  color: #e67e22;
}

.cart-controls {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.5rem;
}

.btn-add-to-cart {
  background: #3498db;
  color: white;
  border: none;
  padding: 0.6rem 1.2rem;
  border-radius: 25px;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.3s ease;
  min-width: 120px;
}

.btn-add-to-cart:hover:not(:disabled) {
  background: #2980b9;
  transform: scale(1.05);
}

.btn-add-to-cart:disabled {
  background: #bdc3c7;
  cursor: not-allowed;
  transform: none;
}

.quantity-controls {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background: #f8f9fa;
  padding: 0.3rem;
  border-radius: 20px;
  animation: slideIn 0.3s ease;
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

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes slideIn {
  from { opacity: 0; transform: translateX(10px); }
  to { opacity: 1; transform: translateX(0); }
}

@media (max-width: 768px) {
  .card-content {
    padding: 1rem;
  }
  
  .course-title {
    font-size: 1.1rem;
  }
  
  .price {
    font-size: 1.2rem;
  }
  
  .btn-add-to-cart {
    padding: 0.5rem 1rem;
    font-size: 0.9rem;
    min-width: 110px;
  }
}
</style>