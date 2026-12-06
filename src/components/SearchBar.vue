<script setup>
defineProps({ modelValue: { type: String, required: true } })
const emit = defineEmits(['update:modelValue'])
</script>

<template>
  <label class="app__search">Поиск по названию
    <input class="field" type="search" :value="modelValue" @input="emit('update:modelValue', $event.target.value)">
  </label>
</template>
