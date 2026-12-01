<script setup>
defineProps({
  visivel: {
    type: Boolean,
    required: true
  },
  mensagem: {
    type: String,
    default: ''
  },
  tipo: {
    type: String,
    default: 'sucesso'
  }
})

defineEmits(['fechar'])
</script>

<template>
  <Transition name="slide-fade">
    <div
      v-if="visivel"
      :class="['toast', `toast--${tipo}`]"
      role="alert"
    >
      <span>{{ mensagem }}</span>
      <button
        @click="$emit('fechar')"
        class="toast-fechar"
        aria-label="Fechar notificação"
      >
        &times;
      </button>
    </div>
  </Transition>
</template>

<style scoped>
.toast {
  position: fixed;
  bottom: 24px;
  right: 24px;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px 20px;
  border-radius: 8px;
  color: #ffffff;
  font-family: sans-serif;
  font-size: 14px;
  font-weight: 500;
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.15);
  z-index: 9999;
}

.toast--sucesso {
  background-color: #16a34a;
}

.toast--erro {
  background-color: #dc2626;
}

.toast--aviso {
  background-color: #ecbf2c;
  color: black;
}

.toast-fechar {
  background: transparent;
  border: none;
  color: inherit;
  font-size: 20px;
  line-height: 1;
  cursor: pointer;
  opacity: 0.8;
}

.toast-fechar:hover {
  opacity: 1;
}

/* Animações do <Transition> */
.slide-fade-enter-active {
  transition: all 0.3s ease-out;
}

.slide-fade-leave-active {
  transition: all 0.25s cubic-bezier(1, 0.5, 0.8, 1);
}

.slide-fade-enter-from,
.slide-fade-leave-to {
  transform: translateY(20px);
  opacity: 0;
}
</style>