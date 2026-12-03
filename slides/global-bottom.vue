<script setup lang="ts">
import { useNav } from '@slidev/client'
const { currentPage, currentLayout } = useNav()
</script>

<template>
  <div v-if="currentLayout !== 'cover'" class="footer-bar">
    <span>Nhóm 12 · Contract Testing (Pact) cho Twenty CRM</span>
    <span>{{ currentPage }}</span>
  </div>
</template>
