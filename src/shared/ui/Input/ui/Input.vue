<script setup lang="ts">
import type { IInput } from "../types";

const props = defineProps<IInput>();
</script>

<template>
  <div class="block">
    <input :type="props.type" />
  </div>
</template>

<style scoped lang="scss">
// .block {
// }
</style>
