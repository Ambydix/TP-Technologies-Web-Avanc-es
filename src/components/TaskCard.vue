<!-- Fichier contenant la carte sur laquelle est inscrite une tâche dans le tableau -->

<script setup>
defineProps({
  task: { //La tâche contenue dans la carte
    type: Object,
    required: true,
  },
})

const emit= defineEmits(["modifyTask","deleteTask"]) // On émet au composant supérieur en cas de demande de modification ou suppression de carte
</script>

<!-- 
Sur click, on émet le signal "modifier la tâche : task"
Affiche une couleur de carte différente selon la priorité
On affiche le reward seulement si la tâche est complétée
Si la tâche n'est pas complétée, on peut la supprimer
-->

<template>
  <div :data-id="task.id" @click="emit('modifyTask',task)" > 
    <article v-if="task.priority == 'Low'" style="background: #47E300;"> 
      <h3>{{ task.title }}</h3>
      <p>Due Date : {{ task.dueDate }}</p>
      <p>{{ task.description }}</p>
      <p>Priority : {{ task.priority }}</p>
      <p>Status : {{ task.status }}</p>
      <p v-if="task.status == 'Finished'">Reward: {{ task.reward }}</p> 
      <button v-if="!(task.status == 'Finished')" @click.stop="emit('deleteTask', task.id)">Delete Task</button> 
    </article>

    <article v-else-if="task.priority == 'Medium'" style="background: #E3B600;">
      <h3>{{ task.title }}</h3>
      <p>Due Date : {{ task.dueDate }}</p>
      <p>{{ task.description }}</p>
      <p>Priority : {{ task.priority }}</p>
      <p>Status : {{ task.status }}</p>
      <p v-if="task.status == 'Finished'">Reward: {{ task.reward }}</p>
      <button v-if="!(task.status == 'Finished')" @click.stop="emit('deleteTask', task.id)">Delete Task</button>
    </article>

    <article v-else style="background: #E32D00;">
      <h3>{{ task.title }}</h3>
      <p>Due Date : {{ task.dueDate }}</p>
      <p>{{ task.description }}</p>
      <p>Priority : {{ task.priority }}</p>
      <p>Status : {{ task.status }}</p>
      <p v-if="task.status == 'Finished'">Reward: {{ task.reward }}</p>
      <button v-if="!(task.status == 'Finished')" @click.stop="emit('deleteTask', task.id)">Delete Task</button>
    </article>
  </div>
</template>

