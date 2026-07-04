<script setup lang="ts">
import Promised from "./Promised.vue";

const sleep = (ms: number) => {
  return new Promise<number>((resolve) => {
    setTimeout(() => {
      resolve(100);
    }, ms);
  });
};
</script>

<template>
  <Promised :promise="sleep(5000)">
    <template #loading>
      <p>Loading...</p>
    </template>

    <template #data="{ data }">
      <p>{{ data }}</p>
    </template>
  </Promised>
</template>
