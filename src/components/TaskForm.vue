<script setup lang="ts">
import { ref } from "vue";

const emit = defineEmits<{
  addTask: [newTask: string];
}>();

const newTask = ref("");
const error = ref("");

function formSubmit() {
  if (!newTask.value.trim()) {
    error.value = "Please enter a task.";
    return;
  }
  emit("addTask", newTask.value);
  newTask.value = "";
  error.value = "";
}
</script>

<template>
  <form @submit.prevent="formSubmit">
    <label for="new-task">
      New Task
      <input
        v-model="newTask"
        placeholder="Add a new task"
        :aria-invalid="!!error || undefined"
        @input="error = ''"
      />
      <small v-if="error" id="invalid-helper">{{ error }}</small>
    </label>
    <div class="button-container">
      <button>Add</button>
    </div>
  </form>
</template>
