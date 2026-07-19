<script setup lang="ts">
import BaseTextarea from '@/components/BaseTextarea.vue';
import BaseTextInput from '@/components/BaseTextInput.vue'
import { ref } from 'vue'

const firstName = ref('')
const lastName = ref('')
const myTextarea = ref('')
</script>

<template>
  <main>
    <h1>Sandbox Page</h1>
    <p>{{ firstName }} - {{ lastName }}</p>
    <p>{{ myTextarea }}</p>
    <BaseTextInput
      id="first-name"
      placeholder="My test placeholder"
      v-model:first-name="firstName"
      v-model:last-name="lastName"
      label="First name"
    />

    <BaseTextarea
      id="my-textarea"
      placeholder="My test placeholder"
      label="My textarea"
      v-model="myTextarea"
    />
  </main>
</template>

<style scoped></style>
