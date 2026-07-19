<script setup lang="ts">
defineOptions({
  inheritAttrs: false,
})

defineProps({
  id: {
    type: String,
    required: true,
  },
  label: {
    type: String,
    required: true,
  },
})

const value = defineModel<string>('modelValue')
</script>

<template>
  <div class="form-control">
    <label class="label" :for="id">
      <span class="label-text font-medium">{{ label }}</span>
    </label>
    <textarea :name="id" :id="id" class="textarea textarea-bordered w-full" v-bind="$attrs" v-model="value"></textarea>
  </div>
</template>

<style scoped></style>
