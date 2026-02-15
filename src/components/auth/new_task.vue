<template>
<h1 class="text-blue-800 font-bold">New Task</h1>
<input type="text" v-model="newtask" placeholder="enter new task"> 
<button @click="addTask" class="bg-blue-800">Add Task</button>

<div v-for="(task, index) in tasks" :key="index" class="task-item">
  <span :class="{ completed: task.completed }">{{ task.name }}</span>
  <div>
    <button @click="completeTask(index)" class="bg-green-600">Complete</button>
    <button @click="deleteTask(index)" class="bg-red-600">Delete</button>
  </div>
</div>
</template>

<script setup>
import { ref } from 'vue'

const newtask = ref('')
const tasks = ref([])

const addTask = () => {
  if (newtask.value.trim()) {
    tasks.value.push({ name: newtask.value, completed: false })
    newtask.value = ''
  }
}

const completeTask = (index) => {
  tasks.value[index].completed = !tasks.value[index].completed
}

const deleteTask = (index) => {
  tasks.value.splice(index, 1)
}
</script>

<style scoped>
.task-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 10px;
  padding: 10px;
  border: 1px solid #ccc;
}

.completed {
  text-decoration: line-through;
}

button {
  margin-left: 5px;
  padding: 5px 10px;
  color: white;
  border: none;
  cursor: pointer;
}
</style>