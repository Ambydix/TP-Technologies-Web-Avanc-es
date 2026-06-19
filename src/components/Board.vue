<script setup>
import Column from './Column.vue'
defineProps({
    tasks: { type: Array, required: true }, //On récupère les différentes tâches et status dans un props
  statuses: { type: Array, required: true }
})

const emit= defineEmits(["modifyTask","deleteTask","moveTask"]) //On envoie les emits à App.vue
</script>

<!-- Pour chaque status, on créé une colonne à laquelle on envoie toutes les tâches -->

<template>
  <table>
    <thead>
        <tr>
            <th v-for="status in statuses" :key="status">{{ status }}</th>
        </tr>
    </thead>
    <tbody>
      <tr>
        <Column v-for="status in statuses" :key="status" :tasks="tasks" :status="status" 
        @modifyTask="(task) => emit('modifyTask',task)" 
        @deleteTask="(taskId) => emit('deleteTask',taskId)"
        @moveTask="(data) => emit('moveTask', data)"/>
      </tr>
    </tbody>

</table>
</template>