<template>
  <main>
    <!-- Header -->
    <header>
      <img src="./assets/logo.svg" alt="" />
      <h2>Pinia Tasks</h2>
    </header>

    <div class="new-task-form">
      <addTaskForm />
    </div>

    <!-- Filter buttons -->
    <div class="filter-buttons">
      <button @click="filter = 'all'">All tasks</button>
      <button @click="filter = 'favs'">Favorite tasks</button>
    </div>

    <!-- Loading -->
    <div class="loading" v-if="loading">Loading tasks...</div>

    <!-- Task lists -->
    <div class="task-lists" v-if="filter === 'all'">
      <p>
        You have <span>{{ tasks.length }}</span> tasks left to do
      </p>
      <div v-for="task in tasks" :key="task">
        <taskDetails :task="task" />
      </div>
    </div>
    <div class="task-lists" v-if="filter === 'favs'">
      <p>
        You have <span>{{ favCount }}</span> tasks left to do
      </p>
      <div v-for="task in favs" :key="task">
        <taskDetails :task="task" />
      </div>
    </div>
    
    <div class="button-container">
      <button class="reset" @click="taskStore.$reset">Reset</button>
    </div>
  </main>
</template>

<script setup>
import { ref } from "vue";
import { storeToRefs } from "pinia";
import { useTaskStore } from "./stores/taskStore";
import taskDetails from "./components/taskDetails.vue";
import addTaskForm from "./components/addtaskForm.vue";

const taskStore = useTaskStore();

const { tasks, loading, favs, totalCount, favCount } = storeToRefs(taskStore);

taskStore.getTasks();

const filter = ref("all");
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

main {
  width: 100%;
}

header {
  width: 100%;
  height: 75px;
  padding: 5px 0;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 25px;
  box-shadow: 4px 4px 16px rgb(226, 222, 222);
}
header img {
  height: 100%;
  width: auto;
  object-fit: contain;
  transform: rotate(-15deg);
}
header h2 {
  font-weight: bold;
}

.filter-buttons {
  margin: 25px auto;
  max-width: 600px;
  display: flex;
  justify-content: flex-end;
  gap: 15px;
}
.filter-buttons button {
  padding: 5px 25px;
  border: none;
  background: transparent;
  box-shadow: 2px 2px 4px #ededed, -2px -2px 4px #ededed;
  cursor: pointer;
  transition: 0.5s;
}
.filter-buttons button:hover {
  box-shadow: 4px 4px 8px #cecdcd, -4px -4px 8px #d4d4d4;
}

.loading {
  max-width: 600px;
  margin: 25px auto;
}

.task-lists {
  margin: 25px auto;
  max-width: 600px;
  display: flex;
  flex-direction: column;
  gap: 25px;
}
.task-lists p span {
  font-weight: bold;
  color: red;
}

.button-container {
  margin: 25px 0;
  width: 100%;
  display: flex;
  justify-content: center;
}
.button-container button {
  padding: 7.5px 25px;
  max-width: 600px;
  font-weight: bold;
  background: #ffcb43;
  border: none;
  border-radius: 8px;
  transition: .5s;
  cursor: pointer;
}
.button-container button:hover {
  background: #ca9b27;
  transform: scale(1.05);
}
</style>