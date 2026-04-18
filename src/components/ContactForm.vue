<script setup>
import { computed, reactive, watch } from 'vue'

const props = defineProps({
  editingContact: {
    type: Object,
    default: null,
  },
  isSubmitting: {
    type: Boolean,
    default: false,
  },
})

const emit = defineEmits(['submit-contact', 'cancel-edit'])

const form = reactive({
  id: null,
  name: '',
  email: '',
  phone: '',
})

const errors = reactive({
  name: '',
  email: '',
  phone: '',
})

const hasErrors = computed(() => Object.values(errors).some(Boolean))
const isEditing = computed(() => Boolean(props.editingContact?.id))

const resetForm = () => {
  form.id = null
  form.name = ''
  form.email = ''
  form.phone = ''
}

const resetErrors = () => {
  errors.name = ''
  errors.email = ''
  errors.phone = ''
}

watch(
  () => props.editingContact,
  (contact) => {
    resetErrors()

    if (contact) {
      form.id = contact.id
      form.name = contact.name
      form.email = contact.email
      form.phone = contact.phone
      return
    }

    resetForm()
  },
  { immediate: true }
)

const validateForm = () => {
  resetErrors()

  if (!form.name.trim()) {
    errors.name = 'Le nom est obligatoire.'
  }

  if (!form.email.trim()) {
    errors.email = "L'email est obligatoire."
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
    errors.email = "Le format de l'email est invalide."
  }

  if (!form.phone.trim()) {
    errors.phone = 'Le telephone est obligatoire.'
  } else if (!/^[0-9+\s-]{8,20}$/.test(form.phone)) {
    errors.phone = 'Le format du telephone est invalide.'
  }

  return !hasErrors.value
}

const handleSubmit = () => {
  if (!validateForm()) {
    return
  }

  emit('submit-contact', {
    id: form.id,
    name: form.name.trim(),
    email: form.email.trim(),
    phone: form.phone.trim(),
  })

  if (!isEditing.value) {
    resetForm()
  }
}

const handleCancel = () => {
  resetErrors()
  resetForm()
  emit('cancel-edit')
}
</script>

<template>
  <form class="space-y-4" @submit.prevent="handleSubmit">
    <div v-if="hasErrors" class="alert-error">
      Veuillez corriger les erreurs du formulaire.
    </div>

    <div>
      <label for="name" class="mb-1 block text-sm font-bold text-slate-700">Nom complet</label>
      <input id="name" v-model="form.name" type="text" class="field" placeholder="Ex: Alice Dupont" />
      <p v-if="errors.name" class="mt-1 text-xs font-semibold text-rose-600">{{ errors.name }}</p>
    </div>

    <div>
      <label for="email" class="mb-1 block text-sm font-bold text-slate-700">Email</label>
      <input
        id="email"
        v-model="form.email"
        type="email"
        class="field"
        placeholder="Ex: alice@example.com"
      />
      <p v-if="errors.email" class="mt-1 text-xs font-semibold text-rose-600">{{ errors.email }}</p>
    </div>

    <div>
      <label for="phone" class="mb-1 block text-sm font-bold text-slate-700">Telephone</label>
      <input id="phone" v-model="form.phone" type="tel" class="field" placeholder="Ex: 0612345678" />
      <p v-if="errors.phone" class="mt-1 text-xs font-semibold text-rose-600">{{ errors.phone }}</p>
    </div>

    <div class="flex flex-wrap gap-2 pt-2">
      <button type="submit" class="btn-primary" :disabled="isSubmitting">
        {{ isSubmitting ? 'Envoi en cours...' : isEditing ? 'Mettre a jour' : 'Ajouter le contact' }}
      </button>

      <button v-if="isEditing" type="button" class="btn-secondary" :disabled="isSubmitting" @click="handleCancel">
        Annuler
      </button>
    </div>
  </form>
</template>
