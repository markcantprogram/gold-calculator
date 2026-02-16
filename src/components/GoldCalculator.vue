<template>
  <div class="page calculator-container">
    <div class="glass-card calculator-card">
      <div class="header">
        <h2>Gold Price Calculator - Philippines</h2>
        <p class="welcome-text">Welcome, {{ userName }}!</p>
      </div>
      <div class="six-grid">
        <KaratCalculatorCard karat="24K" />
        <KaratCalculatorCard karat="23K" />
        <KaratCalculatorCard karat="22K" />
        <KaratCalculatorCard karat="18K" />
        <KaratCalculatorCard karat="14K" />
        <KaratCalculatorCard karat="10K" />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import KaratCalculatorCard from './KaratCalculatorCard.vue'

defineProps<{
  userName: string
}>()
</script>

<style scoped>
.calculator-container {
  width: 100%;
}

.calculator-card {
  padding: 40px;
  width: 100%;
  max-width: 1100px;
  position: relative;
}

.header {
  margin-bottom: 30px;
}

h2 {
  color: var(--text);
  margin-bottom: 10px;
  font-size: 2em;
  text-align: center;
}

.welcome-text {
  color: var(--muted);
  text-align: center;
  font-size: 1.1em;
}

.six-grid {
  margin-top: 18px;
  display: grid;
  grid-template-columns: repeat(1, minmax(0, 1fr));
  gap: 16px;
}

@media (min-width: 900px) {
  .six-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
</style>
