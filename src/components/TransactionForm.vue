<script setup>
import { ref, watch, computed } from 'vue'

const props = defineProps({
  categories: Array,
  transaction: Object
})

const emit = defineEmits(['add', 'update', 'cancel'])

const formData = ref({
  type: 'expense',
  category: '',
  amount: '',
  description: '',
  date: new Date().toISOString().split('T')[0]
})

const isEditing = computed(() => !!props.transaction)

// Watch for transaction changes (when editing)
watch(() => props.transaction, (newTransaction) => {
  if (newTransaction) {
    formData.value = {
      id: newTransaction.id,
      type: newTransaction.type,
      category: newTransaction.category,
      amount: newTransaction.amount,
      description: newTransaction.description,
      date: newTransaction.date
    }
  } else {
    resetForm()
  }
}, { immediate: true })

const filteredCategories = computed(() => {
  return props.categories.filter(cat =>
    cat.type === formData.value.type || cat.type === 'both'
  )
})

// Reset category when type changes if current category is not valid for new type
watch(() => formData.value.type, (newType) => {
  if (formData.value.category) {
    const category = props.categories.find(cat => cat.id === formData.value.category)
    if (category && category.type !== newType && category.type !== 'both') {
      formData.value.category = ''
    }
  }
})

const handleSubmit = () => {
  if (!formData.value.category || !formData.value.amount || !formData.value.date) {
    alert('Please fill in all required fields')
    return
  }

  const transaction = {
    ...formData.value,
    amount: parseFloat(formData.value.amount)
  }

  if (isEditing.value) {
    emit('update', transaction)
  } else {
    emit('add', transaction)
  }

  resetForm()
}

const resetForm = () => {
  formData.value = {
    type: 'expense',
    category: '',
    amount: '',
    description: '',
    date: new Date().toISOString().split('T')[0]
  }
}

const handleCancel = () => {
  resetForm()
  emit('cancel')
}
</script>

<template>
  <div class="card">
    <h3 class="text-xl font-semibold text-gray-900 mb-4">
      {{ isEditing ? 'Edit Transaction' : 'Add New Transaction' }}
    </h3>

    <form @submit.prevent="handleSubmit" class="space-y-4">
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <!-- Type -->
        <div>
          <label class="label">Type *</label>
          <select v-model="formData.type" class="input-field" required>
            <option value="income">Income</option>
            <option value="expense">Expense</option>
          </select>
        </div>

        <!-- Category -->
        <div>
          <label class="label">Category *</label>
          <select v-model="formData.category" class="input-field" required>
            <option value="" disabled>Select a category</option>
            <option
              v-for="cat in filteredCategories"
              :key="cat.id"
              :value="cat.id"
            >
              {{ cat.name }}
            </option>
          </select>
        </div>

        <!-- Amount -->
        <div>
          <label class="label">Amount *</label>
          <input
            v-model="formData.amount"
            type="number"
            step="0.01"
            min="0"
            class="input-field"
            placeholder="0.00"
            required
          />
        </div>

        <!-- Date -->
        <div>
          <label class="label">Date *</label>
          <input
            v-model="formData.date"
            type="date"
            class="input-field"
            required
          />
        </div>
      </div>

      <!-- Description -->
      <div>
        <label class="label">Description</label>
        <textarea
          v-model="formData.description"
          class="input-field"
          rows="3"
          placeholder="Enter transaction details..."
        ></textarea>
      </div>

      <!-- Buttons -->
      <div class="flex gap-3 justify-end">
        <button
          type="button"
          @click="handleCancel"
          class="btn-secondary"
        >
          Cancel
        </button>
        <button
          type="submit"
          class="btn-primary"
        >
          {{ isEditing ? 'Update' : 'Add' }} Transaction
        </button>
      </div>
    </form>
  </div>
</template>
