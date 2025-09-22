<script setup lang="ts">
import { computed, ref } from "vue";
import TaskForm from "./components/TaskForm.vue";
import TasksList from "./components/TasksList.vue";
import type { Task, TaskFilter } from "./types";

const tasks = ref<Task[]>([]);
const filter = ref<TaskFilter>("all");

function addTask(newTask: string) {
  const task: Task = {
    id: crypto.randomUUID(),
    title: newTask,
    completed: false,
  };
  tasks.value.push(task);
}

function toggleTaskCompletion(id: string) {
  const task = tasks.value.find((task) => task.id === id);
  if (task) {
    task.completed = !task.completed;
  }
}

function removeTask(id: string) {
  tasks.value = tasks.value.filter((task) => task.id !== id);
}

const getCompletedTasks = computed(() => {
  return `${tasks.value.filter((task) => task.completed).length} /
      ${tasks.value.length} tasks completed`;
});
</script>

<template>
  <main>
    <h1>Tasks app</h1>
    <TaskForm @add-task="addTask" />
    <h3 v-if="tasks.length === 0">add tasks to get started</h3>
    <h3 v-else>
      {{ getCompletedTasks }}
    </h3>
    <div v-if="tasks.length > 0" class="button-container">
      <button
        class="secondary"
        @click="filter = 'all'"
        :class="{ contrast: filter === 'all' }"
      >
        All
      </button>
      <button
        class="secondary"
        @click="filter = 'todo'"
        :class="{ contrast: filter === 'todo' }"
      >
        Todo
      </button>
      <button
        class="secondary"
        @click="filter = 'completed'"
        :class="{ contrast: filter === 'completed' }"
      >
        Completed
      </button>
    </div>
    <TasksList
      :tasks="
        tasks.filter((task) => {
          if (filter === 'all') return true;
          if (filter === 'todo') return !task.completed;
          if (filter === 'completed') return task.completed;
        })
      "
      @toggle-task-completion="toggleTaskCompletion"
      @remove-task="removeTask"
    />
  </main>
</template>

<style>
main {
  max-width: 800px;
  margin: 4rem auto;
  padding-inline: 2rem;
}

.button-container {
  display: flex;
  justify-content: end;
  gap: 0.5rem;
}
</style>
