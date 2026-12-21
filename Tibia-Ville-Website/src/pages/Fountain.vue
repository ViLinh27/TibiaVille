<script setup lang="ts">
import DisplayMD from '@/components/DisplayMD.vue';

import makeawishsim from '../markdown/Fountain/Make-a-wish-simulator.md?raw'
const btnText = " Make a wish simulator Idea"
</script>

<template>
  <div>
     <h2 class="page_headers">Fountain</h2>
     <DisplayMD :button_Text="btnText" :mdFile="makeawishsim" />
  </div>
</template>

<style scoped></style>