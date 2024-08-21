<script setup lang="ts">
interface nameProps {
  name: string;
}

const props = defineProps<nameProps>();
</script>
<template>
  <div class="card">
    {{ name }}
    <p>x</p>
  </div>
</template>
<style scoped>
.card {
  background-color: rgb(27, 60, 138);
  width: 28%;
  color: white;
  border-radius: 1rem;
  padding: 1rem;
  margin-right: 0.5rem;
  margin-bottom: 1rem;
  position: relative;
}
.card p {
  position: absolute;
  top: -30%;
  left: 92.5%;
  cursor: pointer;
  color: rgba(255, 255, 255, 0.178);
}
</style>
