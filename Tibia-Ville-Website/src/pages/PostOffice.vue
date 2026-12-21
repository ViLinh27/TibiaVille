<script setup lang="ts">
import DisplayMD from '@/components/DisplayMD.vue';

import howpostofficeworks from '../markdown/PostOffice/1-How-does-the-post-office-work.md?raw'
const btnText = " how the post office works"
</script>

<template>
  <div>
     <h2 class="page_headers">Post Office</h2>
     <DisplayMD :button_Text="btnText" :mdFile="howpostofficeworks" />
  </div>
</template>

<style scoped></style>