<script setup lang="ts">
import DisplayMD from '@/components/DisplayMD.vue';
import howrecordstoreworks from '../markdown/RecordStore/1-How-does-the-record-store-work.md?raw'
const btnText = " How record store works"
import coolsongs from '../markdown/RecordStore/Cool-songs-I-like.md?raw';
const btnText2 = " Cool Songs I like"
</script>

<template>
  <div>
     <h2 class="page_headers">Record Store</h2>
     <DisplayMD :button_Text="btnText" :mdFile="howrecordstoreworks" />
     <DisplayMD :button_Text="btnText2" :mdFile="coolsongs" />
  </div>
</template>

<style scoped></style>