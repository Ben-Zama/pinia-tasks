<template>
    <div class="task">
        <p>{{ task.title }}</p>
        <div class="icons">
            <i @click="taskStore.deleteTask(task.id)" class="ph-fill ph-trash"></i>
            <i @click="taskStore.toggleFav(task.id)" class="ph-fill ph-heart" :class="{ active: task.isFav }"></i>
        </div>
    </div>
</template>

<script setup>
import { useTaskStore } from '@/stores/taskStore';

defineProps(['task'])
const taskStore = useTaskStore() 
</script>

<style>
.task {
    width: 100%;
    padding: 15px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: 2px 2px 8px #ebeaea, -2px -2px 8px #ebeaea;
}
.task p {
    font-weight: bold;
}
.task .icons {
    display: flex;
    gap: 15px;
    font-size: 20px;
    color: grey;
}
.task .icons i {
    cursor: pointer;
}
.task .icons i.active {
    color: red;
}
</style>