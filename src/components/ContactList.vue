<script setup>
import ContactItem from './ContactItem.vue'

defineProps({
  contacts: {
    type: Array,
    default: () => [],
  },
  isLoading: {
    type: Boolean,
    default: false,
  },
  error: {
    type: String,
    default: '',
  },
})

const emit = defineEmits(['edit-contact', 'delete-contact'])

const handleEdit = (contact) => emit('edit-contact', contact)
const handleDelete = (contact) => emit('delete-contact', contact)
</script>

<template>
  <div v-if="isLoading" class="flex flex-col items-center justify-center gap-3 py-10">
    <div class="h-10 w-10 animate-spin rounded-full border-4 border-cyan-200 border-t-cyan-600"></div>
    <p class="text-sm font-semibold text-slate-600">Chargement des contacts...</p>
  </div>

  <div v-else-if="error" class="alert-error">
    {{ error }}
  </div>

  <div v-else-if="contacts.length === 0" class="rounded-xl border border-dashed border-slate-300 bg-slate-50 p-8 text-center text-slate-500">
    Aucun contact trouve.
  </div>

  <div v-else class="overflow-hidden rounded-xl border border-slate-200">
    <div class="hidden bg-slate-100 px-4 py-3 text-xs font-bold uppercase tracking-wide text-slate-600 md:grid md:grid-cols-[1.2fr_1.4fr_1fr_auto]">
      <span>Nom</span>
      <span>Email</span>
      <span>Telephone</span>
      <span class="text-right">Actions</span>
    </div>

    <ul>
      <ContactItem
        v-for="contact in contacts"
        :key="contact.id"
        :contact="contact"
        @edit-contact="handleEdit"
        @delete-contact="handleDelete"
      />
    </ul>
  </div>
</template>
