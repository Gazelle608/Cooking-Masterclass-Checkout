<template>
  <div id="app">
    <AppHeader 
      :cart-item-count="cartItemCount"
      @clear-cart="clearCart"
    />
    
    <main class="main-content">
      <div class="container">
        <div class="two-column-layout">
          <div class="catalogue-section">
            <div class="catalogue-header">
              <h2>Available Cooking Classes</h2>
              <div class="catalogue-stats">
                <span class="stat">{{ filteredCourses.length }} courses</span>
                <span class="stat">{{ availableCount }} available</span>
                <button 
                  class="filter-btn" 
                  :class="{ active: showAvailableOnly }"
                  @click="toggleFilter"
                >
                  {{ showAvailableOnly ? 'Show All' : 'Available Only' }}
                </button>
              </div>
            </div>
            
            <div class="courses-grid">
              <CourseCard
                v-for="course in filteredCourses"
                :key="course.id"
                :course="course"
                :cart-items="cart"
                @add-to-cart="addToCart"
                @update-quantity="updateQuantity"
                @remove-from-cart="removeFromCart"
              />
            </div>
          </div>
          
          <div class="cart-section">
            <div class="cart-header">
              <h3>Shopping Cart</h3>
              <div class="cart-badge">{{ cartItemCount }} item{{ cartItemCount !== 1 ? 's' : '' }}</div>
            </div>
            
            <div class="cart-items" v-if="cart.length > 0">
              <CartItem
                v-for="item in cart"
                :key="item.id"
                :item="item"
                @update-quantity="updateCartItemQuantity"
                @remove="removeFromCart"
              />
            </div>
            
            <div class="empty-cart" v-else>
              <div class="empty-icon">🛒</div>
              <p>Your cart is empty</p>
              <p class="empty-hint">Add courses to see them here</p>
            </div>
            
            <CartSummary
              v-if="cart.length > 0"
              :subtotal="cartSubtotal"
              :total-items="cartItemCount"
              @apply-discount="applyDiscount"
            />
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script>
import { courses } from './data/courses.js'
import AppHeader from './components/Header.vue'
import CourseCard from './components/CourseCard.vue'
import CartItem from './components/CartItem.vue'
import CartSummary from './components/CartSummary.vue'

export default {
  name: 'App',
  components: {
    AppHeader,
    CourseCard,
    CartItem,
    CartSummary
  },
  data() {
    return {
      courses: courses,
      cart: [],
      showAvailableOnly: false,
      discountApplied: false,
      discountAmount: 0
    }
  },
  computed: {
    filteredCourses() {
      if (this.showAvailableOnly) {
        return this.courses.filter(course => course.available)
      }
      return this.courses
    },
    availableCount() {
      return this.courses.filter(course => course.available).length
    },
    cartSubtotal() {
      return this.cart.reduce((total, item) => {
        return total + (item.price * item.quantity)
      }, 0)
    },
    cartItemCount() {
      return this.cart.reduce((total, item) => total + item.quantity, 0)
    }
  },
  methods: {
    formatPrice(price) {
      return price.toFixed(2).replace(/\B(?=(\d{3})+(?!\d))/g, ",")
    },
    toggleFilter() {
      this.showAvailableOnly = !this.showAvailableOnly
    },
    addToCart(course) {
      const existingItem = this.cart.find(item => item.id === course.id)
      
      if (existingItem) {
        existingItem.quantity += 1
      } else {
        this.cart.push({
          ...course,
          quantity: 1
        })
      }
      this.saveCartToStorage()
    },
    updateQuantity({ id, change }) {
      const item = this.cart.find(item => item.id === id)
      if (item) {
        item.quantity = Math.max(1, item.quantity + change)
        this.saveCartToStorage()
      }
    },
    updateCartItemQuantity({ id, change }) {
      this.updateQuantity({ id, change })
    },
    removeFromCart(id) {
      this.cart = this.cart.filter(item => item.id !== id)
      this.saveCartToStorage()
    },
    clearCart() {
      this.cart = []
      this.discountApplied = false
      this.discountAmount = 0
      this.saveCartToStorage()
    },
    applyDiscount(amount) {
      this.discountApplied = true
      this.discountAmount = amount
    },
    saveCartToStorage() {
      localStorage.setItem('cookingMasterclassCart', JSON.stringify(this.cart))
    },
    loadCartFromStorage() {
      const savedCart = localStorage.getItem('cookingMasterclassCart')
      if (savedCart) {
        this.cart = JSON.parse(savedCart)
      }
    }
  },
  mounted() {
    this.loadCartFromStorage()
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #000000, #716b69);
  color: #333;
  line-height: 1.6;
}

#app {
  min-height: 100vh;
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 1rem;
}

.main-content {
  padding: 2rem 0;
}

.two-column-layout {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 2rem;
  animation: fadeIn 0.5s ease;
}

.catalogue-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  flex-wrap: wrap;
  gap: 1rem;
}

.catalogue-header h2 {
  color: #2c3e50;
  font-size: 2rem;
}

.catalogue-stats {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.stat {
  background: #ecf0f1;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.9rem;
  color: #7f8c8d;
}

.filter-btn {
  background: #95a5a6;
  color: white;
  border: none;
  padding: 0.7rem 1.5rem;
  border-radius: 25px;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.3s ease;
}

.filter-btn.active {
  background: #3498db;
}

.filter-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}

.courses-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
  gap: 2rem;
  margin-bottom: 2rem;
}

.cart-section {
  background: white;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  height: fit-content;
  position: sticky;
  top: 2rem;
}

.cart-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  padding-bottom: 1rem;
  border-bottom: 2px solid #f0f0f0;
}

.cart-header h3 {
  margin: 0;
  font-size: 1.3rem;
  color: #2c3e50;
}

.cart-badge {
  background: #3498db;
  color: white;
  padding: 0.3rem 0.8rem;
  border-radius: 15px;
  font-size: 0.9rem;
  font-weight: 600;
}

.cart-items {
  max-height: 400px;
  overflow-y: auto;
  margin-bottom: 1.5rem;
  padding-right: 0.5rem;
}

.cart-items::-webkit-scrollbar {
  width: 6px;
}

.cart-items::-webkit-scrollbar-track {
  background: #f1f1f1;
  border-radius: 3px;
}

.cart-items::-webkit-scrollbar-thumb {
  background: #bdc3c7;
  border-radius: 3px;
}

.empty-cart {
  text-align: center;
  padding: 2rem 0;
}

.empty-icon {
  font-size: 3rem;
  opacity: 0.3;
  margin-bottom: 1rem;
}

.empty-cart p {
  color: #7f8c8d;
  margin: 0.5rem 0;
}

.empty-hint {
  font-size: 0.9rem;
  opacity: 0.7;
}

@media (max-width: 1024px) {
  .two-column-layout {
    grid-template-columns: 1.5fr 1fr;
    gap: 1.5rem;
  }
  
  .courses-grid {
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  }
}

@media (max-width: 768px) {
  .two-column-layout {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
  
  .cart-section {
    position: static;
    order: -1;
  }
  
  .courses-grid {
    grid-template-columns: 1fr;
  }
  
  .catalogue-header {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .catalogue-header h2 {
    font-size: 1.6rem;
  }
  
  .main-content {
    padding: 1.5rem 0;
  }
}

@media (max-width: 480px) {
  .container {
    padding: 0 0.5rem;
  }
  
  .courses-grid {
    gap: 1rem;
  }
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
</style>