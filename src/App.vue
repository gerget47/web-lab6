<script setup>
import { computed, nextTick, ref, watch } from 'vue'
import TodoList from './components/TodoList.vue'
import AddTodoModal from './components/AddTodoModal.vue'
import SearchBar from './components/SearchBar.vue'
import ThemeToggle from './components/ThemeToggle.vue'

const tasks = ref([])
const search = ref('')
const dark = ref(false)
const modalOpen = ref(false)
const editingTask = ref(null)
let nextId = 1
let modalTrigger = null

const query = computed(() => search.value.trim().toLowerCase())
const visibleTasks = computed(() => tasks.value
  .filter(task => task.title.toLowerCase().includes(query.value))
  .sort((first, second) => Number(first.done) - Number(second.done)))

watch(dark, value => {
  document.documentElement.dataset.theme = value ? 'dark' : 'light'
}, { immediate: true })

function openModal(task = null) {
  modalTrigger = document.activeElement
  editingTask.value = task
  modalOpen.value = true
}

function closeModal() {
  modalOpen.value = false
  editingTask.value = null
  nextTick(() => modalTrigger?.focus())
}

function saveTask(title) {
  if (editingTask.value) {
    editingTask.value.title = title
  } else {
    tasks.value.push({ id: nextId++, title, done: false })
  }
  closeModal()
}

function toggleTask(task) {
  task.done = !task.done
}

function deleteTask(task) {
  tasks.value = tasks.value.filter(item => item.id !== task.id)
}
</script>

<template>
  <main class="app">
    <header class="app__header">
      <h1 class="app__title">Список задач</h1>
      <ThemeToggle v-model="dark" />
    </header>

    <div class="app__toolbar">
      <SearchBar v-model="search" />
      <button class="button" type="button" @click="openModal()">Добавить задачу</button>
    </div>

    <TodoList
      :tasks="visibleTasks"
      :searching="Boolean(query)"
      @toggle="toggleTask"
      @edit="openModal"
      @delete="deleteTask"
    />
  </main>

  <AddTodoModal
    v-if="modalOpen"
    :task="editingTask"
    @save="saveTask"
    @close="closeModal"
  />
</template>
