<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Is this stock photo what it claims to be?</h1>
    <p>A quick pre-purchase check for AI-generated or recycled stock images.</p>
    <FaceSeekWidget kind="ai" :ref-code="ref" />
    <p><small>Licence checks still belong with the agency.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
