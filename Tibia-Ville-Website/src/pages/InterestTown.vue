<script setup lang="ts">
import DisplayMD from '@/components/DisplayMD.vue';

import masterlist from '../markdown/InterestTown/Masterlistformoodmenu.md?raw';
import moodmenuexplained from '../markdown/InterestTown/Moodmenuexplained.md?raw';
import exploring from '../markdown/InterestTown/3-Exploring.md?raw'
import restoring from '../markdown/InterestTown/4-Restoring.md?raw'
import enjoying from '../markdown/InterestTown/Enjoying.md?raw';
import creating from '../markdown/InterestTown/2-Creating.md?raw'
import recharging from '../markdown/InterestTown/5-Recharging.md?raw'
import focusing from '../markdown/InterestTown/1-Focusing.md?raw'
const masterlisttxt = " Master List"
const mmetext = " Mood Menu Explained"
const focusText = " Focusing"
const createText = " Creating"
const exploreText = " Exploring"
const restoreText = " Restoring"
const rechargetext = " Recharging"
const enjoyText = " Enjoying"
</script>

<template>
  <div>
     <h2 class="page_headers">Interest Town</h2>
     <DisplayMD :button_Text="masterlisttxt" :mdFile="masterlist" />
     <DisplayMD :button_Text="mmetext" :mdFile="moodmenuexplained" />
     <DisplayMD :button_Text="focusText" :mdFile="focusing" />
     <DisplayMD :button_Text="createText" :mdFile="creating" />
     <DisplayMD :button_Text="exploreText" :mdFile="exploring" />
     <DisplayMD :button_Text="restoreText" :mdFile="restoring" />
     <DisplayMD :button_Text="rechargetext" :mdFile="recharging" />
     <DisplayMD :button_Text="enjoyText" :mdFile="enjoying" />
  </div>
</template>

<style scoped></style>