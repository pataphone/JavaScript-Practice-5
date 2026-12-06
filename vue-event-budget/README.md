Після розпакування проєкт встановлюється через npm ci й збирається через npm run build

Команди для запуску додатка:
cd vue-event-budget
npm install
npm run dev


computed() створює властивість, яка оновлюється, коли змінюються дані.

const visibleExpenses = computed(() => {
  if (filter.value === 'all') {
    return expenses.value
  }

  return expenses.value.filter(expense => expense.category === filter.value)
})

Якщо у фільтрі категорії обрано усі категорії, то повертає весь список витрат. Якщо вибрана якась категорія, то фільтрує список та повертає тільки витрати з тієї категорії

const totalAmount = computed(() => {
  return visibleExpenses.value.reduce((sum, expense) => sum + expense.amount, 0)
})

Рахує та повертає суму всіх витрат, які видно в списку