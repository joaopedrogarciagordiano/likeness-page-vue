<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Protect your likeness</h1>
    <p>Fake giveaways and scam DMs use creators' faces. Check regularly where yours is used.</p>
    <FaceSeekWidget kind="ai" :ref-code="ref" />
    <p><small>Keep screenshots and links when you file a report.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
