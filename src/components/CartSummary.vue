<template>
  <div class="cart-summary">
    <div class="summary-header">
      <h3>Order Summary</h3>
      <div class="cart-count">{{ totalItems }} item{{ totalItems !== 1 ? 's' : '' }}</div>
    </div>
    
    <div class="summary-details">
      <div class="summary-row">
        <span>Subtotal</span>
        <span>R{{ formatPrice(subtotal) }}</span>
      </div>
      
      <div class="summary-row">
        <span>Tax (15%)</span>
        <span>R{{ formatPrice(tax) }}</span>
      </div>
      
      <div class="coupon-section" v-if="!discountApplied">
        <div class="coupon-input">
          <input 
            type="text" 
            v-model="couponCode" 
            placeholder="Enter coupon code"
            @keyup.enter="applyCoupon"
          />
          <button class="btn-apply" @click="applyCoupon">Apply</button>
        </div>
        <div class="coupon-error" v-if="couponError">{{ couponError }}</div>
      </div>
      
      <div class="summary-row discount" v-if="discountApplied">
        <span>Discount ({{ discountPercentage }}%)</span>
        <span>-R{{ formatPrice(discountAmount) }}</span>
      </div>
      
      <div class="summary-row total">
        <span>Total</span>
        <span>R{{ formatPrice(grandTotal) }}</span>
      </div>
    </div>
    
    <div class="summary-actions">
      <button class="btn-checkout" :disabled="totalItems === 0">
        Proceed to Checkout
      </button>
      <button class="btn-continue" @click="$emit('continue-shopping')">
        Continue Shopping
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CartSummary',
  props: {
    subtotal: {
      type: Number,
      default: 0
    },
    totalItems: {
      type: Number,
      default: 0
    }
  },
  emits: ['apply-discount'],
  data() {
    return {
      couponCode: '',
      couponError: '',
      discountApplied: false,
      discountPercentage: 10,
      discountAmount: 0
    }
  },
  computed: {
    tax() {
      return this.subtotal * 0.15; // 15% tax
    },
    grandTotal() {
      return this.subtotal + this.tax - this.discountAmount;
    }
  },
  methods: {
    formatPrice(price) {
      return price.toFixed(2).replace(/\B(?=(\d{3})+(?!\d))/g, ",");
    },
    applyCoupon() {
      if (this.couponCode.trim().toUpperCase() === 'SAVE10') {
        this.discountAmount = this.subtotal * (this.discountPercentage / 100);
        this.discountApplied = true;
        this.couponError = '';
        this.$emit('apply-discount', this.discountAmount);
      } else if (this.couponCode.trim() === '') {
        this.couponError = 'Please enter a coupon code';
      } else {
        this.couponError = 'Invalid coupon code. Try SAVE10 for 10% off';
      }
    }
  },
  watch: {
    subtotal() {
      if (this.discountApplied) {
        this.discountAmount = this.subtotal * (this.discountPercentage / 100);
      }
    }
  }
}
</script>

<style scoped>
.cart-summary {
  background: white;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  animation: slideInRight 0.5s ease;
}

.summary-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  padding-bottom: 1rem;
  border-bottom: 2px solid #f0f0f0;
}

.summary-header h3 {
  margin: 0;
  font-size: 1.3rem;
  color: #2c3e50;
}

.cart-count {
  background: #3498db;
  color: white;
  padding: 0.3rem 0.8rem;
  border-radius: 15px;
  font-size: 0.9rem;
  font-weight: 600;
}

.summary-details {
  margin-bottom: 1.5rem;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  padding: 0.5rem 0;
  font-size: 0.95rem;
}

.summary-row.total {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 2px solid #f0f0f0;
  font-size: 1.3rem;
  font-weight: bold;
  color: #2c3e50;
}

.summary-row.discount {
  color: #27ae60;
  font-weight: 600;
}

.coupon-section {
  margin: 1rem 0;
  padding: 1rem;
  background: #f8f9fa;
  border-radius: 8px;
}

.coupon-input {
  display: flex;
  gap: 0.5rem;
}

.coupon-input input {
  flex: 1;
  padding: 0.7rem;
  border: 2px solid #ddd;
  border-radius: 6px;
  font-size: 0.9rem;
}

.coupon-input input:focus {
  outline: none;
  border-color: #3498db;
}

.btn-apply {
  background: #2ecc71;
  color: white;
  border: none;
  padding: 0.7rem 1.2rem;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.3s ease;
}

.btn-apply:hover {
  background: #27ae60;
  transform: translateY(-2px);
}

.coupon-error {
  margin-top: 0.5rem;
  color: #e74c3c;
  font-size: 0.85rem;
  text-align: center;
}

.summary-actions {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
}

.btn-checkout {
  background: #2ecc71;
  color: white;
  border: none;
  padding: 1rem;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn-checkout:hover:not(:disabled) {
  background: #27ae60;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(39, 174, 96, 0.3);
}

.btn-checkout:disabled {
  background: #bdc3c7;
  cursor: not-allowed;
}

.btn-continue {
  background: transparent;
  color: #3498db;
  border: 2px solid #3498db;
  padding: 0.8rem;
  border-radius: 8px;
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn-continue:hover {
  background: #3498db;
  color: white;
  transform: translateY(-2px);
}

@keyframes slideInRight {
  from { opacity: 0; transform: translateX(20px); }
  to { opacity: 1; transform: translateX(0); }
}

@media (max-width: 768px) {
  .cart-summary {
    padding: 1rem;
  }
  
  .summary-header h3 {
    font-size: 1.1rem;
  }
  
  .btn-checkout,
  .btn-continue {
    padding: 0.8rem;
    font-size: 0.9rem;
  }
}
</style>