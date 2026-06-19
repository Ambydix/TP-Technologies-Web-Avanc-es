<!-- Fichier contenant le squelette du modal, qui permettra d'afficher le formulaire de modification de tâche en cas de click sur la tâche -->
<script setup>
const emit = defineEmits(['close'])
</script>

<template>
  <div class="overlay" @click.self="emit('close')">
    <div class="modal">

      <header>
        <slot name="header">Default Title</slot>
        <button @click="emit('close')">✕</button>
      </header>

      <main>
        <slot />
      </main>

      <footer>
        <slot name="footer" />
      </footer>

    </div>
  </div>
</template>

