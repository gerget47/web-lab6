<script setup>
import TodoItem from './TodoItem.vue'

defineProps({
  tasks: { type: Array, required: true },
  searching: Boolean
})

const emit = defineEmits(['toggle', 'edit', 'delete'])
</script>

<template>
  <ul v-if="tasks.length" class="tasks" aria-label="Задачи">
    <TodoItem
      v-for="task in tasks"
      :key="task.id"
      :task="task"
      @toggle="emit('toggle', task)"
      @edit="emit('edit', task)"
      @delete="emit('delete', task)"
    />
  </ul>
  <p v-else role="status">{{ searching ? 'Ничего не найдено' : 'Задач пока нет' }}</p>
</template>
