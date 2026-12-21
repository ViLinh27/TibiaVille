<script setup lang="ts">
import DisplayMD from '@/components/DisplayMD.vue';

import merchIdDesign from '../markdown/ShoppingCenter/Merch-that-doesnt-exist-but-I-will-design.md?raw';
const btnText = " merch I'd like to design"
import merchIwant from '../markdown/ShoppingCenter/Merch-I-want.md?raw';
const btnText2 = " merch I'd like to buy"
import coolfashion from '../markdown/ShoppingCenter/Cool-fashion.md?raw';
const btnText3 = " cool fashion"
</script>

<template>
  <div>
     <h2 class="page_headers">Shopping Center</h2>
     <DisplayMD :button_Text="btnText" :mdFile="merchIdDesign" />
     <DisplayMD :button_Text="btnText2" :mdFile="merchIwant" />
     <DisplayMD :button_Text="btnText3" :mdFile="coolfashion" />
  </div>
</template>

<style scoped></style>