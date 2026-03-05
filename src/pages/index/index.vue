<script setup>
import Comp from './Comp.vue';
</script>

<template>
  <Comp 
    @prop-event="console.log"
    @emit-event="console.log"
    @attr-event="console.log"
  ></Comp>
</template>
