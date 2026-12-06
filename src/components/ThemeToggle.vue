<script setup>
defineProps({ modelValue: Boolean })
const emit = defineEmits(['update:modelValue'])
</script>

<template>
  <button class="button" type="button" :aria-pressed="modelValue" @click="emit('update:modelValue', !modelValue)">
    Тёмная тема
  </button>
</template>
