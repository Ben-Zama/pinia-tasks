<template>
  <form @submit.prevent="handleSubmit">
    <input type="text" placeholder="I need to..." v-model="newTask" />
    <button type="submit">Add</button>
  </form>
</template>

<script setup>
import { ref } from "vue";
import { useTaskStore } from "@/stores/taskStore";

const taskStore = useTaskStore();

const newTask = ref("");

const handleSubmit = () => {
  if (newTask.value.length > 0) {
    taskStore.addTask({
      id: Math.floor(Math.random() * 10000),
      title: newTask.value,
      isFav: false,
    });
    newTask.value = "";
  }
};
</script>

<style>
form {
    margin: 25px auto;
    max-width: 600px;
    display: flex;
    justify-content: center;
    gap: 5px;
}
form input {
    width: 50%;
    padding: 7.5px 15px;
    border-radius: 8px;
    outline: none;
}
form button {
    padding: 7.5px 25px;
    font-weight: bold;
    background: #ffcb43;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    transition: .5s;
}
form button:hover {
  background: #e7b434;
  transform: scale(1.05);
}
</style>