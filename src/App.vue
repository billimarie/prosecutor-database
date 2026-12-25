<script setup>
// App.vue is now just a shell. All page logic lives in src/views/.
</script>

<template>
  <RouterView :key="$route.params.id" />
</template>