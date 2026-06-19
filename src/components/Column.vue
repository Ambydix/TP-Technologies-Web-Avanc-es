<script setup>
import { VueDraggable } from 'vue-draggable-plus'
import TaskCard from './TaskCard.vue'
import { computed } from 'vue'
const props = defineProps({
    tasks: { type: Array, required: true }, //On créé des props tasks et status pour ne prendre que les cartes du status voulu et choisi dans Board.vue
  status: { type: String, required: true } 
})

const emit= defineEmits(["modifyTask","deleteTask","moveTask"]) //On émet au composant supérieur

const tasksByStatus = computed(() => props.tasks.filter(task => task.status == props.status)) //On utilise computed pour calculer automatiquement la liste des tâches actuelles et on ne recalcule que l'on qu'on observe un changement
</script>

<!-- 
//VueDraggable est utilisé pour pouvoir faire le drag and drop. Une classe "drag-zone" est utilisée pour couvrir la zone vers laquelle il est possible de décaler la tâche
On émet au composant supérieur
On choisi les tâches du status choisi et on les envoie à une TaskCard chacune
-->

<template>
    <td>
    <VueDraggable class="drag-zone" :modelValue="tasksByStatus" group="tasks" ghost-class="ghost" :animation="200" @add="(event) => emit('moveTask', { event, status: props.status})"> 
        <TaskCard v-for="task in tasksByStatus" :key="task.id" :task="task" 
        @modifyTask="(task) => emit('modifyTask',task)" 
        @deleteTask="(taskId) => emit('deleteTask',taskId)"/>
    </VueDraggable>
    </td>   
</template>

<!-- Style nécessaire pour la zone de drag and drop et le ghost-->

<style scoped>
    .drag-zone {
        min-height: 500px;
        height: 100%;
    }
    .ghost {
    opacity: 0;
    }

</style>
