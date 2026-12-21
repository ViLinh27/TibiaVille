<script setup lang="ts">
import DisplayMD from '@/components/DisplayMD.vue';
import codewips from '../markdown/BulletinBoard/CodeWIPprojects.md?raw';
import craftwips from '../markdown/BulletinBoard/CodeWIPprojects.md?raw'
import writingwips from '../markdown/BulletinBoard/WritingWIPprojects.md?raw'

const btnText = " Coding WIPs"
const btnText2 = " Craft WIPs"
const btnText3 = " Writing WIPs"
</script>

<template>
  <div>
     <h2 class="page_headers">Bulletin Board</h2>
     <DisplayMD :button_Text="btnText" :mdFile="codewips" />
     <DisplayMD :button_Text="btnText2" :mdFile="craftwips" />
     <DisplayMD :button_Text="btnText3" :mdFile="writingwips" />
  </div>
</template>

<style scoped></style>