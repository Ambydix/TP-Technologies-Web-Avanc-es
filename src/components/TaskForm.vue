
<!-- Fichier contenant le formulaire de création et de modification de tâche -->
<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
    task: { type: Object, default: null }, //On créé un objet qui sera utilisé pour stocker la tâche à ajouter ou modifier et initialiser ses champs
})

const emit = defineEmits(['addTask']) //On fait remonter la tâche à ajouter au fichier App.vue

const idModifyTask = ref(0) //On initialise les champs du formulaire avec les valeurs par défaut
const title = ref('')
const dueDate = ref('')
const description = ref('')
const priority = ref('Medium')
const taskStatus = ref('To Do')
const reward = ref('')

watch(() => props.task, (newTask) => { //A chaque fois qu'on choisi la tâche a modifiér, on actualise les champs du formulaire pour coller
  if (newTask) {
    idModifyTask.value = newTask.id
    title.value = newTask.title
    dueDate.value = newTask.dueDate
    description.value = newTask.description
    priority.value = newTask.priority
    taskStatus.value = newTask.status
    reward.value = newTask.reward
  }
}, { immediate: true })

function addTask() { //A chaque fois qu'on veut ajouter une tâche, on envoie la tâche à ajouter à App.vue, puis on réinitialise les champs
        emit( "addTask", {
        id: idModifyTask.value,
        title: title.value,
        dueDate: dueDate.value,
        description: description.value,
        priority: priority.value,
        status: taskStatus.value,
        reward: reward.value,
            })
    title.value = ''
    dueDate.value = ''
    description.value = ''
    priority.value = 'Medium'
    taskStatus.value = 'To Do'
    reward.value = ''
}
</script>

<!-- On évite que la page se recharge à chaque validation du formulaire et on ajoute la tâche à chaque validation (addTask)
Les champs à remplir sont de sorte qu'ils doivent nécessairement être remplis ("required")
Et on utilise v-model pour actualiser les valeurs des champs en direct -->

<template>
  <form @submit.prevent="addTask"> 
    <label> 
        Title: <input v-model="title" type="text" required title="Title of the task">
    </label>
    <br>
    <br>
    <label>
        Due Date:<input v-model="dueDate" type="text" required title="Due Date of the task">
    </label>
    <br>
    <br>
    <label>
        Description: <input type="text" v-model="description" required title="Description of the task" size="50">
    </label>
    <br>
    <br>
    <label>
        Priority:
        <select v-model="priority">
            <option value="Low">Low</option>
            <option value="Medium" selected>Medium</option>
            <option value="High">High</option>
        </select>
    </label>
    <br>
    <br>
    <label>
        Status:
        <select v-model="taskStatus">
            <option value="To Do" selected>To Do</option>
            <option value="In Progress">In Progress</option>
            <option value="In Validation">In Validation</option>
            <option value="Finished">Finished</option>
        </select>
    </label>
    <br>
    <br>
    <label>
        Reward: <input type="text" v-model="reward" required title="Reward of the task">
    </label>
    <br>
    <br>
    <slot name="submit">
  <button type="submit">Add Task</button>
</slot>
</form>
</template>