<script setup lang ="ts">
import { RouterLink } from 'vue-router';
import { ref } from 'vue';

const isResp = ref(false);

function navToggle() {
    isResp.value = !isResp.value;
}
</script>

<template>
    <div>
        <header>
            <h1>Welcome Visitor!</h1>
            <RouterLink to="/">
                <img src="../assets/dogLOGO.png" alt="" class="header-img"/>
            </RouterLink>
            <p>
                This is Tibia-Ville, my own little corner of the internet I can
                 tailor for myself
            </p>
        </header>
    </div>
</template>