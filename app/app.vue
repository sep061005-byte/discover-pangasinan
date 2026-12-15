<script setup>
import '~/assets/css/main.css'

const config = useRuntimeConfig()
const siteBackground = `linear-gradient(rgba(247, 245, 237, 0.48), rgba(247, 245, 237, 0.58)), url('${config.app.baseURL}images/hundred-islands-hero.jpg')`
</script>

<template>
  <div class="site-shell">
    <div
      class="site-backdrop"
      aria-hidden="true"
      :style="{ backgroundImage: siteBackground }"
    ></div>

    <div class="site-content">
      <Navbar />

      <NuxtPage />
    </div>
  </div>
</template>

<style>
.site-shell {
  position: relative;
  isolation: isolate;
  min-height: 100vh;
}

.site-backdrop {
  position: fixed;
  inset: 0;
  z-index: -1;
  background-position: center;
  background-repeat: no-repeat;
  background-size: cover;
}

.site-content {
  position: relative;
}
</style>