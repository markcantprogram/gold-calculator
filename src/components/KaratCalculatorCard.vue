<template>
  <div class="glass-panel karat-card">
    <div class="karat-header">
      <h3>{{ karat }} Calculator</h3>
      <p class="karat-subtitle">Enter values to compute total amount (PHP)</p>
    </div>

    <form @submit.prevent="calculate" class="karat-form">
      <div class="form-group">
        <label :for="`weight-${karat}`">Weight</label>
        <input
          :id="`weight-${karat}`"
          v-model.number="formData.weight"
          type="number"
          required
          min="0"
          step="0.01"
          placeholder="Enter gold weight"
        />
      </div>

      <div class="form-group">
        <label :for="`rate-${karat}`">Gold Rate ({{ karat }}, per gram)</label>
        <input
          :id="`rate-${karat}`"
          v-model.number="formData.goldRate"
          type="number"
          required
          min="0"
          step="0.01"
          placeholder="Enter gold rate"
        />
      </div>

      <div class="form-group">
        <label :for="`making-${karat}`">Making Charge</label>
        <input
          :id="`making-${karat}`"
          v-model.number="formData.makingCharge"
          type="number"
          required
          min="0"
          step="0.01"
          placeholder="Enter making charge"
        />
      </div>

      <button type="submit" class="btn btn-primary calc-btn">Calculate</button>
    </form>

    <div v-if="totalAmount > 0" class="glass-panel result">
      <div class="row">
        <span>Gold Value ({{ formData.weight }}g × ₱{{ formData.goldRate.toFixed(2) }})</span>
        <span class="amt">₱{{ goldValue.toFixed(2) }}</span>
      </div>
      <div class="row">
        <span>Making Charge</span>
        <span class="amt">₱{{ formData.makingCharge.toFixed(2) }}</span>
      </div>
      <div class="row">
        <span>Subtotal</span>
        <span class="amt">₱{{ subtotal.toFixed(2) }}</span>
      </div>
      <div class="row">
        <span>Tax (12%)</span>
        <span class="amt">₱{{ taxAmount.toFixed(2) }}</span>
      </div>
      <div class="row total">
        <span>Total Amount</span>
        <span class="amt">₱{{ totalAmount.toFixed(2) }}</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'

const props = defineProps<{
  karat: '24K' | '23K' | '22K' | '18K' | '14K' | '10K'
}>()

const formData = ref({
  weight: 0,
  goldRate: 0,
  makingCharge: 0
})

const goldValue = computed(() => formData.value.weight * formData.value.goldRate)
const subtotal = computed(() => goldValue.value + formData.value.makingCharge)
const taxAmount = computed(() => subtotal.value * 0.12)
const totalAmount = computed(() => subtotal.value + taxAmount.value)

const calculate = () => {
  // reactive computed values handle the math
  void props.karat
}
</script>

<style scoped>
.karat-card {
  padding: 22px;
}

.karat-header {
  margin-bottom: 14px;
}

.karat-header h3 {
  margin: 0;
  font-size: 18px;
  color: var(--text);
}

.karat-subtitle {
  margin: 4px 0 0;
  color: var(--muted);
  font-size: 13px;
}

.karat-form {
  display: grid;
  gap: 12px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

label {
  font-size: 13px;
  font-weight: 600;
  color: rgba(255, 255, 255, 0.82);
}

.calc-btn {
  margin-top: 4px;
  width: 100%;
}

.result {
  margin-top: 14px;
  padding: 12px;
  display: grid;
  gap: 8px;
  border-color: rgba(251, 191, 36, 0.22);
  background: linear-gradient(180deg, rgba(251, 191, 36, 0.12), rgba(255, 255, 255, 0.06));
}

.row {
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 12px;
  padding: 10px 12px;
  display: flex;
  justify-content: space-between;
  gap: 10px;
  font-size: 14px;
}

.amt {
  font-weight: 700;
  color: rgba(255, 255, 255, 0.94);
}

.total {
  background: linear-gradient(135deg, rgba(251, 191, 36, 0.32) 0%, rgba(245, 158, 11, 0.18) 100%);
  border-color: rgba(251, 191, 36, 0.28);
  color: white;
  font-weight: 800;
}

.total .amt {
  color: white;
}
</style>

