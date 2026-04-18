<script setup>
defineProps({
  contact: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['edit-contact', 'delete-contact'])
</script>

<template>
  <li class="border-t border-slate-200 first:border-t-0">
    <div class="grid gap-2 px-4 py-3 md:grid-cols-[1.2fr_1.4fr_1fr_auto] md:items-center md:gap-4">
      <div>
        <p class="text-xs font-bold uppercase text-slate-500 md:hidden">Nom</p>
        <p class="font-semibold text-slate-800">{{ contact.name }}</p>
      </div>

      <div>
        <p class="text-xs font-bold uppercase text-slate-500 md:hidden">Email</p>
        <p class="text-slate-700">{{ contact.email }}</p>
      </div>

      <div>
        <p class="text-xs font-bold uppercase text-slate-500 md:hidden">Telephone</p>
        <p class="text-slate-700">{{ contact.phone }}</p>
      </div>

      <div class="mt-2 flex items-center gap-2 md:mt-0 md:justify-end">
        <button class="btn-secondary !px-3 !py-2" @click="emit('edit-contact', contact)">
          Modifier
        </button>
        <button class="btn-danger !px-3 !py-2" @click="emit('delete-contact', contact)">
          Supprimer
        </button>
      </div>
    </div>
  </li>
</template>
