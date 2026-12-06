
<script setup>
import { ref, computed, watch } from 'vue'

const initialExpenses = [
  { id: 1, name: 'Папір', amount: 200, category: 'materials' },
  { id: 2, name: 'Вода', amount: 160, category: 'food' },
  { id: 3, name: 'Оренда проєктора', amount: 300, category: 'equipment' },
]

const storageKey = 'frontend.event-budget.expenses.v1'

function loadExpenses() {
  try {
    const saved = localStorage.getItem(storageKey)

    if (saved !== null) {
      const expenses = JSON.parse(saved)

      if (Array.isArray(expenses)) {
        return expenses
      }
    }
  } catch (error) {
    console.log('Помилка читання localStorage')
  }

  return [...initialExpenses]
}

const expenses = ref(loadExpenses())

const name = ref('')
const amount = ref(null)
const category = ref('materials')
const filter = ref('all')

const categories = {
  materials: 'Матеріали',
  food: 'Частування',
  equipment: 'Техніка'
}

const visibleExpenses = computed(() => {
  if (filter.value === 'all') {
    return expenses.value
  }

  return expenses.value.filter(expense => expense.category === filter.value)
})

const totalAmount = computed(() => {
  return visibleExpenses.value.reduce((sum, expense) => sum + expense.amount, 0)
})

function addExpense() {
  const expenseName = name.value.trim()

  if (!expenseName) return
  if (!Number.isInteger(amount.value)) return
  if (amount.value < 1 || amount.value > 1000000) return

  const newId = expenses.value.length
    ? Math.max(...expenses.value.map(expense => expense.id)) + 1
    : 1

  expenses.value.push({
    id: newId,
    name: expenseName,
    amount: amount.value,
    category: category.value
  })

  name.value = ''
  amount.value = null
}

function removeExpense(id) {
  expenses.value = expenses.value.filter(expense => expense.id !== id)
}

watch(expenses, (newExpenses) => {
  try {
    localStorage.setItem(storageKey, JSON.stringify(newExpenses))
  } catch (error) {
    console.log('Помилка запису localStorage')
  }
}, { deep: true })
</script>

<template>
  <div>

    <h1>Бюджет події</h1>
    <h3>Виконав студент КН б-11 Сердюк Ярослав</h3>

    <form @submit.prevent="addExpense">
      <div>
        <label for="name">Назва витрати:</label>
        <input id="name" type="text"v-model="name"required>
      </div>

      <div>
        <label for="amount">Сума (грн):</label>
        <input id="amount" type="number" v-model.number="amount" required min="1" max="1000000" step="1">
      </div>

      <div>
        <label for="category">Категорія:</label>
        <select id="category" v-model="category">
          <option value="materials">Матеріали</option>
          <option value="food">Частування</option>
          <option value="equipment">Техніка</option>
        </select>
      </div>

      <button type="submit">Додати витрату</button>
    </form>

    <hr>

    <div>
      <label for="filter">Фільтр категорій:</label>
      <select id="filter" v-model="filter">
        <option value="all">Усі категорії</option>
        <option value="materials">Матеріали</option>
        <option value="food">Частування</option>
        <option value="equipment">Техніка</option>
      </select>
    </div>

    <h2>Список витрат</h2>

    <ul v-if="visibleExpenses.length > 0">
      <li v-for="expense in visibleExpenses" :key="expense.id">
        {{ expense.name }} — {{ expense.amount }} грн —
        {{ categories[expense.category] }}

        <button @click="removeExpense(expense.id)">Прибрати</button>
      </li>
    </ul>

    <p v-else>Витрат у цій категорії немає.</p>
    <h2>Загальна сума: {{ totalAmount }} грн</h2>
  
  </div>
</template>

<style>

* {
  box-sizing: border-box;
}

#app {
  max-width: 650px;
  margin: 0 auto;
}

h1, h3 {
  text-align: center;
}

h2 {
  font-size: 20px;
  margin-top: 25px;
}

form {
  background: white;
  padding: 20px;
  border-radius: 8px;
  border: 1px solid #ddd;
}

form div {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
  font-size: 14px;
}

input, select {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
  background: white;
}

button {
  padding: 10px 15px;
  border: none;
  border-radius: 5px;
  background: #333;
  color: white;
}

button:hover {
  background: #555;
}

hr {
  border: none;
  border-top: 1px solid #ddd;
  margin: 25px 0;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  background: white;
  border: 1px solid #ddd;
  border-radius: 5px;
  padding: 12px;
  margin-bottom: 10px;
  font-size: 14px;
}


@media (max-width: 500px) {
  body {
    padding: 15px;
  }

  li {
    flex-wrap: wrap;
  }
}
</style>