<script setup>

import { defineProps } from 'vue';

const props = defineProps(['title', 'isDone']);

</script>

<template>
  <li :class="['rounded p-2', isDone ? 'done' : '']" >
    <label className="text-xl w-full" >
      <input type="checkbox" name="task" id="1">
      {{ title }}
    </label>
    <hr className="mt-2 text-gray-500">
  </li>
</template>