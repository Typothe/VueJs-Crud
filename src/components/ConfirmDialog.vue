<script setup>
const props = defineProps({
  open: {
    type: Boolean,
    default: false,
  },
  title: {
    type: String,
    default: 'Confirmation',
  },
  message: {
    type: String,
    default: 'Voulez-vous continuer ?',
  },
  confirmText: {
    type: String,
    default: 'Confirmer',
  },
  cancelText: {
    type: String,
    default: 'Annuler',
  },
  loading: {
    type: Boolean,
    default: false,
  },
})

const emit = defineEmits(['confirm', 'cancel'])

const onBackdropClick = (event) => {
  if (event.target === event.currentTarget && !props.loading) {
    emit('cancel')
  }
}
</script>

<template>
  <teleport to="body">
    <transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="opacity-0"
      enter-to-class="opacity-100"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="opacity-100"
      leave-to-class="opacity-0"
    >
      <div
        v-if="open"
        class="fixed inset-0 z-50 flex items-center justify-center bg-slate-900/50 px-4"
        role="dialog"
        aria-modal="true"
        @click="onBackdropClick"
      >
        <div class="w-full max-w-md rounded-2xl border border-slate-200 bg-white p-6 shadow-2xl">
          <h3 class="font-heading text-xl font-bold text-slate-900">
            {{ title }}
          </h3>

          <p class="mt-2 text-sm text-slate-600">
            {{ message }}
          </p>

          <div class="mt-6 flex flex-wrap justify-end gap-2">
            <button
              type="button"
              class="btn-secondary"
              :disabled="loading"
              @click="emit('cancel')"
            >
              {{ cancelText }}
            </button>

            <button
              type="button"
              class="btn-danger"
              :disabled="loading"
              @click="emit('confirm')"
            >
              {{ loading ? 'Suppression...' : confirmText }}
            </button>
          </div>
        </div>
      </div>
    </transition>
  </teleport>
</template>
