<script setup>
import { computed, onMounted, ref } from 'vue'
import axios from 'axios'
import ContactForm from './components/ContactForm.vue'
import ContactList from './components/ContactList.vue'
import ConfirmDialog from './components/ConfirmDialog.vue'

const API_URL = 'http://localhost:3000/contacts'

const contacts = ref([])
const isLoading = ref(false)
const isSubmitting = ref(false)
const fetchError = ref('')
const flashMessage = ref('')
const flashType = ref('success')
const editingContact = ref(null)
const isDeleting = ref(false)
const contactToDelete = ref(null)

const pageTitle = computed(() =>
  editingContact.value ? 'Modifier un contact' : 'Ajouter un contact'
)

const totalContacts = computed(() => contacts.value.length)

const showFlash = (type, message) => {
  flashType.value = type
  flashMessage.value = message
}

const clearFlash = () => {
  flashMessage.value = ''
}

const loadContacts = async () => {
  isLoading.value = true
  fetchError.value = ''

  try {
    const response = await axios.get(API_URL)
    contacts.value = response.data
  } catch (error) {
    fetchError.value =
      error?.message || "Impossible de charger les contacts pour l'instant."
  } finally {
    isLoading.value = false
  }
}

const createContact = async (payload) => {
  const response = await axios.post(API_URL, payload)
  contacts.value = [response.data, ...contacts.value]
  showFlash('success', 'Contact ajoute avec succes.')
}

const updateContact = async (payload) => {
  const response = await axios.put(`${API_URL}/${payload.id}`, payload)

  contacts.value = contacts.value.map((contact) =>
    contact.id === payload.id ? response.data : contact
  )

  editingContact.value = null
  showFlash('success', 'Contact modifie avec succes.')
}

const handleSubmit = async (payload) => {
  isSubmitting.value = true
  clearFlash()

  try {
    if (payload.id) {
      await updateContact(payload)
    } else {
      await createContact(payload)
    }
  } catch (error) {
    showFlash('error', error?.message || "Une erreur est survenue lors de l'envoi.")
  } finally {
    isSubmitting.value = false
  }
}

const handleEdit = (contact) => {
  editingContact.value = { ...contact }
  clearFlash()
}

const handleCancelEdit = () => {
  editingContact.value = null
  showFlash('success', 'Modification annulee.')
}

const openDeleteDialog = (contact) => {
  contactToDelete.value = contact
  clearFlash()
}

const closeDeleteDialog = () => {
  if (isDeleting.value) {
    return
  }

  contactToDelete.value = null
}

const confirmDelete = async () => {
  if (!contactToDelete.value?.id) {
    return
  }

  const contactId = contactToDelete.value.id
  isDeleting.value = true

  clearFlash()

  try {
    await axios.delete(`${API_URL}/${contactId}`)
    contacts.value = contacts.value.filter((contact) => contact.id !== contactId)

    if (editingContact.value?.id === contactId) {
      editingContact.value = null
    }

    showFlash('success', 'Contact supprime avec succes.')
    contactToDelete.value = null
  } catch (error) {
    showFlash(
      'error',
      error?.message || 'La suppression a echoue. Veuillez reessayer.'
    )
  } finally {
    isDeleting.value = false
  }
}

onMounted(loadContacts)
</script>

<template>
  <main class="mx-auto w-full max-w-6xl px-4 py-10 md:px-8 md:py-12">
    <header class="hero-banner mb-8 animate-fade-up">
      <div>
        <p class="mb-3 inline-flex items-center rounded-full border border-cyan-200 bg-cyan-50 px-3 py-1 font-heading text-xs font-bold uppercase tracking-[0.18em] text-cyan-700">
          Application SPA Vue 3
        </p>
        <h1 class="hero-title font-heading text-4xl font-extrabold text-slate-900 md:text-5xl">
          Gestionnaire de Contacts
        </h1>
        <p class="mt-3 max-w-2xl text-slate-600">
          Gere vos contacts facilement avec une API REST locale et une interface moderne.
        </p>
      </div>

      <aside class="stats-card">
        <p class="text-xs font-bold uppercase tracking-wide text-slate-500">Contacts enregistres</p>
        <p class="mt-1 font-heading text-4xl font-extrabold text-slate-900">{{ totalContacts }}</p>
        <p class="mt-1 text-sm text-slate-600">Mise a jour en temps reel</p>
      </aside>
    </header>

    <section class="mb-6 grid gap-7 lg:grid-cols-[1fr_1.35fr]">
      <article class="glass-panel animate-fade-up p-5 md:p-6">
        <h2 class="mb-4 font-heading text-2xl font-bold text-slate-900">
          {{ pageTitle }}
        </h2>

        <ContactForm
          :editing-contact="editingContact"
          :is-submitting="isSubmitting"
          @submit-contact="handleSubmit"
          @cancel-edit="handleCancelEdit"
        />
      </article>

      <article class="glass-panel animate-fade-up p-5 md:p-6">
        <h2 class="mb-4 font-heading text-2xl font-bold text-slate-900">
          Liste des contacts
        </h2>

        <div v-if="flashMessage" :class="flashType === 'success' ? 'alert-success mb-4' : 'alert-error mb-4'">
          {{ flashMessage }}
        </div>

        <ContactList
          :contacts="contacts"
          :is-loading="isLoading"
          :error="fetchError"
          @edit-contact="handleEdit"
          @delete-contact="openDeleteDialog"
        />
      </article>
    </section>

    <ConfirmDialog
      :open="Boolean(contactToDelete)"
      :loading="isDeleting"
      title="Confirmer la suppression"
      :message="`Voulez-vous vraiment supprimer ${contactToDelete?.name || 'ce contact'} ?`"
      confirm-text="Supprimer"
      cancel-text="Annuler"
      @cancel="closeDeleteDialog"
      @confirm="confirmDelete"
    />
  </main>
</template>
