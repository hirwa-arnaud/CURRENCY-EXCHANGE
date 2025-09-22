\<template>
  <div class="currency-exchanger">
    <h1>💱 Currency Exchanger</h1>

    <div class="converter">
      <div class="input-group">
        <label>Amount</label>
        <input type="number" v-model.number="amount" min="0" />
      </div>

      <div class="input-group">
        <label>From</label>
        <select v-model="fromCurrency">
          <option v-for="(rate, code) in rates" :key="code" :value="code">
            {{ code }}
          </option>
        </select>
      </div>

      <div class="input-group">
        <label>To</label>
        <select v-model="toCurrency">
          <option v-for="(rate, code) in rates" :key="code" :value="code">
            {{ code }}
          </option>
        </select>
      </div>
    </div>

    <button @click="convertCurrency">Convert</button>

    <div v-if="convertedAmount !== null" class="result">
      <h2>{{ amount }} {{ fromCurrency }} = {{ convertedAmount }} {{ toCurrency }}</h2>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

// Offline predefined exchange rates (relative to USD)
const rates = {
  USD: 1,
  EUR: 0.91,
  GBP: 0.79,
  JPY: 151.23,
  CAD: 1.36,
  AUD: 1.49,
  CHF: 0.87,
};

const amount = ref(1);
const fromCurrency = ref("USD");
const toCurrency = ref("EUR");
const convertedAmount = ref(null);

const convertCurrency = () => {
  const result = (amount.value / rates[fromCurrency.value]) * rates[toCurrency.value];
  convertedAmount.value = result.toFixed(2);
};
</script>

<style scoped>
.currency-exchanger {
  max-width: 450px;
  margin: 50px auto;
  padding: 30px;
  border-radius: 15px;
  background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
  color: white;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  text-align: center;
  box-shadow: 0 10px 25px rgba(0,0,0,0.2);
}

h1 {
  margin-bottom: 30px;
  font-size: 2rem;
}

.converter {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 15px;
  margin-bottom: 25px;
}

.input-group {
  display: flex;
  flex-direction: column;
  text-align: left;
}

label {
  font-size: 0.9rem;
  margin-bottom: 5px;
}

input, select {
  padding: 10px;
  border-radius: 8px;
  border: none;
  font-size: 1rem;
  outline: none;
}

input {
  text-align: right;
}

button {
  padding: 12px 25px;
  font-size: 1rem;
  border: none;
  border-radius: 10px;
  background: #ff7e5f;
  color: white;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
}

button:hover {
  background: #feb47b;
}

.result {
  margin-top: 20px;
  font-size: 1.3rem;
  font-weight: bold;
  color: #fff;
  background: rgba(255, 255, 255, 0.2);
  padding: 10px;
  border-radius: 10px;
}
</style>
