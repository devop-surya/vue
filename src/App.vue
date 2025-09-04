<template>
  <div class="container">
    <!-- Section 1: Currency Converter -->
    <section class="converter-section">
      <h2>Currency Converter</h2>
      <div class="converter-form">
        <div class="form-group">
          <label for="fromCurrency">From:</label>
          <select v-model="fromCurrency" id="fromCurrency">
            <option v-for="(name, code) in currencies" :key="code" :value="code">
              {{ code }} - {{ name }}
            </option>
          </select>
        </div>

        <div class="form-group">
          <label for="toCurrency">To:</label>
          <select v-model="toCurrency" id="toCurrency">
            <option v-for="(name, code) in currencies" :key="code" :value="code">
              {{ code }} - {{ name }}
            </option>
          </select>
        </div>

        <div class="form-group">
          <label for="amount">Amount:</label>
          <input
            type="number"
            id="amount"
            v-model.number="amount"
            min="0"
            step="any"
          />
        </div>

        <button @click="convertCurrency" :disabled="loading">
          {{ loading ? 'Converting...' : 'Convert' }}
        </button>
      </div>

      <div v-if="conversionResult !== null" class="result">
        <p>
          {{ amount }} {{ fromCurrency }} = <strong>{{ conversionResult.toFixed(4) }}</strong> {{ toCurrency }}
        </p>
        <p>Exchange Rate: 1 {{ fromCurrency }} = {{ exchangeRate.toFixed(6) }} {{ toCurrency }}</p>
      </div>
    </section>

    <!-- Section 2: Latest Rates with Filter -->
    <section class="rates-section">
      <h2>Latest Currency Rates</h2>
      <input
        type="text"
        v-model="filterText"
        placeholder="Filter by currency code or rate"
        class="filter-input"
      />

      <table>
        <thead>
          <tr>
            <th>Currency</th>
            <th>Rate (to USD)</th>
          </tr>
        </thead>
        <tbody>
          <tr
            v-for="(rate, code) in filteredRates"
            :key="code"
          >
            <td>{{ code }} - {{ currencies[code] || 'Unknown' }}</td>
            <td>{{ rate.toFixed(6) }}</td>
          </tr>
        </tbody>
      </table>
    </section>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted, computed } from 'vue';

const API_KEY = '1SMxQumaAcC996SUXGsnlBPW44t2RR82';

const currencies = reactive({});
const fromCurrency = ref('USD');
const toCurrency = ref('AUD');
const amount = ref(100);
const conversionResult = ref(null);
const exchangeRate = ref(0);
const loading = ref(false);

const latestRates = reactive({});
const filterText = ref('');

// Fetch list of currencies
async function fetchCurrencies() {
  try {
    const res = await fetch(`https://api.currencybeacon.com/v1/currencies?api_key=${API_KEY}`);
    const data = await res.json();
    if (data && data.currencies) {
      Object.assign(currencies, data.currencies);
    }
  } catch (error) {
    console.error('Error fetching currencies:', error);
  }
}

// Convert currency
async function convertCurrency() {
  if (!fromCurrency.value || !toCurrency.value || amount.value <= 0) {
    alert('Please select valid currencies and amount.');
    return;
  }
  loading.value = true;
  conversionResult.value = null;
  try {
    const url = `https://api.currencybeacon.com/v1/convert?api_key=${API_KEY}&from=${fromCurrency.value}&to=${toCurrency.value}&amount=${amount.value}`;
    const res = await fetch(url);
    const data = await res.json();
    if (data && data.result) {
      conversionResult.value = data.result;
      exchangeRate.value = data.result / amount.value;
    } 
  } catch (error) {
    console.error(error);
  } finally {
    loading.value = false;
  }
}

// Fetch latest rates
async function fetchLatestRates() {
  try {
    const res = await fetch(`https://api.currencybeacon.com/v1/latest?api_key=${API_KEY}`);
    const data = await res.json();
    if (data && data.rates) {
      Object.assign(latestRates, data.rates);
    }
  } catch (error) {
    console.error('Error fetching latest rates:', error);
  }
}

// Computed filtered rates for Section 2
const filteredRates = computed(() => {
  if (!filterText.value.trim()) {
    return latestRates;
  }
  const filter = filterText.value.trim().toLowerCase();
  return Object.fromEntries(
    Object.entries(latestRates).filter(([code, rate]) => {
      return (
        code.toLowerCase().includes(filter) ||
        rate.toString().includes(filter)
      );
    })
  );
});

onMounted(() => {
  fetchCurrencies();
  fetchLatestRates();
  convertCurrency();
});
</script>

<style scoped>
.container {
  max-width: 900px;
  margin: 2rem auto;
  font-family: Arial, sans-serif;
  padding: 1rem;
  color: #333;
}

h2 {
  margin-bottom: 1rem;
  color: #2c3e50;
}

.converter-section,
.rates-section {
  background: #f9f9f9;
  padding: 1.5rem;
  border-radius: 8px;
  margin-bottom: 2rem;
  box-shadow: 0 2px 8px rgb(0 0 0 / 0.1);
}

.converter-form {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  align-items: flex-end;
}

.form-group {
  display: flex;
  flex-direction: column;
  flex: 1 1 150px;
}

label {
  font-weight: 600;
  margin-bottom: 0.3rem;
}

select,
input[type='number'],
input[type='text'] {
  padding: 0.4rem 0.6rem;
  font-size: 1rem;
  border: 1px solid #ccc;
  border-radius: 4px;
}

button {
  padding: 0.6rem 1.2rem;
  background-color: #0077cc;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 600;
  transition: background-color 0.3s ease;
}

button:disabled {
  background-color: #999;
  cursor: not-allowed;
}

button:hover:not(:disabled) {
  background-color: #005fa3;
}

.result {
  margin-top: 1rem;
  font-size: 1.2rem;
  font-weight: 600;
}

.filter-input {
  width: 100%;
  max-width: 300px;
  margin-bottom: 1rem;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background-color: #0077cc;
  color: white;
}

th,
td {
  padding: 0.6rem 1rem;
  border: 1px solid #ddd;
  text-align: left;
}

tbody tr:nth-child(even) {
  background-color: #f2f2f2;
}
</style>