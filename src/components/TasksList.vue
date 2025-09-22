<script setup lang="ts">
import { defineProps } from "vue";
import type { Task } from "../types";

const props = defineProps<{
  tasks: Task[];
}>();

const emits = defineEmits<{
  toggleTaskCompletion: [id: string];
  removeTask: [id: string];
}>();
</script>

<template>
  <transition-group name="list" tag="div" class="tasks-list">
    <article v-for="task in props.tasks" :key="task.id" class="task">
      <label>
        <input
          type="checkbox"
          @input="emits('toggleTaskCompletion', task.id)"
          :checked="task.completed"
        />
        <span :class="{ completed: task.completed }">{{ task.title }}</span>
      </label>
      <button class="outline" @click="emits('removeTask', task.id)">
        remove
      </button>
    </article>
  </transition-group>
</template>

<style>
.tasks-list {
  margin-top: 1rem;
}

.completed {
  text-decoration: line-through;
}

.task {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.list-enter-active,
.list-leave-active {
  transition: all 0.5s ease;
}
.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(30px);
}
</style>
