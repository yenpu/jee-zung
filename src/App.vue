<script setup>
import { ref, computed, onMounted } from 'vue'
import TransactionForm from './components/TransactionForm.vue'
import TransactionList from './components/TransactionList.vue'
import Summary from './components/Summary.vue'

// State
const transactions = ref([])
const showAddForm = ref(false)
const editingTransaction = ref(null)
const selectedCategory = ref('all')
const selectedType = ref('all')

// Categories
const categories = ref([
  { id: 'salary', name: 'Salary', type: 'income' },
  { id: 'freelance', name: 'Freelance', type: 'income' },
  { id: 'investment', name: 'Investment', type: 'income' },
  { id: 'food', name: 'Food & Dining', type: 'expense' },
  { id: 'transport', name: 'Transport', type: 'expense' },
  { id: 'utilities', name: 'Utilities', type: 'expense' },
  { id: 'entertainment', name: 'Entertainment', type: 'expense' },
  { id: 'shopping', name: 'Shopping', type: 'expense' },
  { id: 'health', name: 'Health', type: 'expense' },
  { id: 'other', name: 'Other', type: 'both' },
])

// Computed
const filteredTransactions = computed(() => {
  return transactions.value.filter(t => {
    const categoryMatch = selectedCategory.value === 'all' || t.category === selectedCategory.value
    const typeMatch = selectedType.value === 'all' || t.type === selectedType.value
    return categoryMatch && typeMatch
  })
})

const balance = computed(() => {
  return transactions.value.reduce((sum, t) => {
    return t.type === 'income' ? sum + t.amount : sum - t.amount
  }, 0)
})

const totalIncome = computed(() => {
  return transactions.value
    .filter(t => t.type === 'income')
    .reduce((sum, t) => sum + t.amount, 0)
})

const totalExpense = computed(() => {
  return transactions.value
    .filter(t => t.type === 'expense')
    .reduce((sum, t) => sum + t.amount, 0)
})

// Methods
const addTransaction = (transaction) => {
  const newTransaction = {
    id: Date.now(),
    ...transaction,
    createdAt: new Date().toISOString()
  }
  transactions.value.unshift(newTransaction)
  saveToLocalStorage()
  showAddForm.value = false
}

const updateTransaction = (transaction) => {
  const index = transactions.value.findIndex(t => t.id === transaction.id)
  if (index !== -1) {
    transactions.value[index] = { ...transaction }
    saveToLocalStorage()
    editingTransaction.value = null
    showAddForm.value = false
  }
}

const deleteTransaction = (id) => {
  transactions.value = transactions.value.filter(t => t.id !== id)
  saveToLocalStorage()
}

const editTransaction = (transaction) => {
  editingTransaction.value = { ...transaction }
  showAddForm.value = true
}

const cancelEdit = () => {
  editingTransaction.value = null
  showAddForm.value = false
}

const saveToLocalStorage = () => {
  localStorage.setItem('accounting-transactions', JSON.stringify(transactions.value))
}

const loadFromLocalStorage = () => {
  const saved = localStorage.getItem('accounting-transactions')
  if (saved) {
    transactions.value = JSON.parse(saved)
  } else {
    // Add some sample data
    transactions.value = [
      {
        id: 1,
        type: 'income',
        category: 'salary',
        amount: 5000,
        description: 'Monthly Salary',
        date: '2025-10-01',
        createdAt: new Date('2025-10-01').toISOString()
      },
      {
        id: 2,
        type: 'expense',
        category: 'food',
        amount: 150,
        description: 'Grocery Shopping',
        date: '2025-10-05',
        createdAt: new Date('2025-10-05').toISOString()
      },
      {
        id: 3,
        type: 'expense',
        category: 'utilities',
        amount: 200,
        description: 'Electricity Bill',
        date: '2025-10-10',
        createdAt: new Date('2025-10-10').toISOString()
      }
    ]
  }
}

// Lifecycle
onMounted(() => {
  loadFromLocalStorage()
})
</script>

<template>
  <div class="min-h-screen bg-gray-50">
    <!-- Header -->
    <header class="bg-white shadow-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4">
        <div class="flex justify-between items-center">
          <div>
            <h1 class="text-3xl font-bold text-gray-900">Personal Accounting</h1>
            <p class="text-sm text-gray-600 mt-1">Track your income and expenses</p>
          </div>
          <button
            @click="showAddForm = !showAddForm"
            class="btn-primary"
          >
            {{ showAddForm ? 'Cancel' : '+ Add Transaction' }}
          </button>
        </div>
      </div>
    </header>

    <!-- Main Content -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
      <!-- Summary Section -->
      <Summary
        :balance="balance"
        :totalIncome="totalIncome"
        :totalExpense="totalExpense"
      />

      <!-- Add Transaction Form -->
      <div v-if="showAddForm" class="mb-6">
        <TransactionForm
          :categories="categories"
          :transaction="editingTransaction"
          @add="addTransaction"
          @update="updateTransaction"
          @cancel="cancelEdit"
        />
      </div>

      <!-- Filters -->
      <div class="card mb-6">
        <div class="flex flex-wrap gap-4">
          <div class="flex-1 min-w-[200px]">
            <label class="label">Filter by Type</label>
            <select v-model="selectedType" class="input-field">
              <option value="all">All Types</option>
              <option value="income">Income</option>
              <option value="expense">Expense</option>
            </select>
          </div>
          <div class="flex-1 min-w-[200px]">
            <label class="label">Filter by Category</label>
            <select v-model="selectedCategory" class="input-field">
              <option value="all">All Categories</option>
              <option
                v-for="cat in categories"
                :key="cat.id"
                :value="cat.id"
              >
                {{ cat.name }}
              </option>
            </select>
          </div>
        </div>
      </div>

      <!-- Transaction List -->
      <TransactionList
        :transactions="filteredTransactions"
        :categories="categories"
        @edit="editTransaction"
        @delete="deleteTransaction"
      />
    </main>
  </div>
</template>
