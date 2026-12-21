<script setup lang="ts">
import DisplayMD from '@/components/DisplayMD.vue';

import howartmuseumworks from '../markdown/ArtMuseum/1-How-does-the-art-museum-work.md?raw'
const btnText = " how the art museum works"

import artistsIvemet from '../markdown/ArtMuseum/Artists-Ive-met.md?raw';
const btnText2 = " Artists I've met"

import artistsIvenevermet from '../markdown/ArtMuseum/Artists-Ive-never-met.md?raw'
const btnText3 = " Artists I've never met"

</script>

<template>
  <div>
    <h2 class="page_headers">Art Museum</h2>
    <DisplayMD :button_Text="btnText" :mdFile="howartmuseumworks"/>
    <DisplayMD :button_Text="btnText2" :mdFile="artistsIvemet"/>
    <DisplayMD :button_Text="btnText3" :mdFile="artistsIvenevermet"/>
  </div>
</template>

<style scoped></style>