<script setup>
defineProps({
  balance: Number,
  totalIncome: Number,
  totalExpense: Number
})

const formatCurrency = (amount) => {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD'
  }).format(amount)
}
</script>

<template>
  <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
    <!-- Total Balance -->
    <div class="card">
      <div class="flex items-center justify-between">
        <div>
          <p class="text-sm font-medium text-gray-600 mb-1">Total Balance</p>
          <p
            class="text-3xl font-bold"
            :class="balance >= 0 ? 'text-green-600' : 'text-red-600'"
          >
            {{ formatCurrency(balance) }}
          </p>
        </div>
        <div
          class="w-12 h-12 rounded-full flex items-center justify-center"
          :class="balance >= 0 ? 'bg-green-100' : 'bg-red-100'"
        >
          <svg
            class="w-6 h-6"
            :class="balance >= 0 ? 'text-green-600' : 'text-red-600'"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"
            />
          </svg>
        </div>
      </div>
    </div>

    <!-- Total Income -->
    <div class="card">
      <div class="flex items-center justify-between">
        <div>
          <p class="text-sm font-medium text-gray-600 mb-1">Total Income</p>
          <p class="text-3xl font-bold text-green-600">
            {{ formatCurrency(totalIncome) }}
          </p>
        </div>
        <div class="w-12 h-12 bg-green-100 rounded-full flex items-center justify-center">
          <svg
            class="w-6 h-6 text-green-600"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M7 11l5-5m0 0l5 5m-5-5v12"
            />
          </svg>
        </div>
      </div>
    </div>

    <!-- Total Expenses -->
    <div class="card">
      <div class="flex items-center justify-between">
        <div>
          <p class="text-sm font-medium text-gray-600 mb-1">Total Expenses</p>
          <p class="text-3xl font-bold text-red-600">
            {{ formatCurrency(totalExpense) }}
          </p>
        </div>
        <div class="w-12 h-12 bg-red-100 rounded-full flex items-center justify-center">
          <svg
            class="w-6 h-6 text-red-600"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M17 13l-5 5m0 0l-5-5m5 5V6"
            />
          </svg>
        </div>
      </div>
    </div>
  </div>
</template>
