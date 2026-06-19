<script setup>
import Board from './components/Board.vue'
import TaskForm from './components/TaskForm.vue' 
import Modal from './components/Modal.vue'
import { ref, watch } from 'vue'

const saved = localStorage.getItem("tasks") //On récupère les tâches enregistrées dans le local storage si elles existent
const tasks = ref(saved ? JSON.parse(saved) : []) //Si il existe des tâches dans le localStorage, on les utilise pour initialiser tasks, sinon, on initialise un tableau vide

watch(tasks, (newTask) => { //On synchronise le localStorage avec le tableau de tâches
  localStorage.setItem("tasks", JSON.stringify(newTask))
}, { deep: true }) 

const statuses = [
  "To Do",
  "In Progress",
  "In Validation",
  "Finished"
]
const showModal = ref(false)
const selectedTask=ref(null)

function addTask(newTask) { //Fonction pour ajouter une tâche
  const index = tasks.value.findIndex(t => t.id == newTask.id)
  if (index != -1) {
    tasks.value[index] = newTask  
  } else {
    const maxId = tasks.value.length > 0 ? Math.max(...tasks.value.map(t => t.id)) : 0
    newTask.id = maxId + 1 
    tasks.value.push(newTask)
  } 
}

function moveTask({event, status}) { //Fonction pour modifier la colonne de la tâche via drag and drop
  const dragged = event.item
  const taskId = parseInt(dragged.dataset.id)
  const index = tasks.value.findIndex(task => task.id == taskId)
  if (index != -1) {
    tasks.value[index].status = status
  }

}

function deleteTask(taskId) { //Fonction pour supprimer une tâche
  tasks.value = tasks.value.filter(t => t.id != taskId)
  }

function onModifyTask(task) { //Fonction pour afficher le Modal, dans le cas où on veut modifier une tâche
  selectedTask.value = task
  showModal.value = true  
}
</script>

<!-- 
On récupère les emits et les dirige vers le fonctions associées
On choisit si on veut, ou non afficher le Modal, pour pouvoir modifier une tâche
  -->

<template>
  
  <Board :tasks="tasks" :statuses="statuses" 
  @modifyTask="(task) => onModifyTask(task)"
  @moveTask="(data) => moveTask(data)"
  @deleteTask="(taskId) => deleteTask(taskId)"/>


  <Modal v-if="showModal" @close="showModal = false">
  <template #header>Modify Task</template>

  <TaskForm :task="selectedTask" @addTask="(task) => { addTask(task); showModal = false }">
    <template #submit>
      <button type="submit">Save Changes</button>
    </template>
  </TaskForm>

</Modal>
  <br>
  <TaskForm :task="null" @addTask="addTask" />
  
</template>

