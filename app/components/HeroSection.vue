
<script setup>
const config = useRuntimeConfig()
const baseURL = config.app.baseURL

const heroImage = `${baseURL}images/hundred-islands-hero.jpg`
</script>

<template>
  <section class="hero">

    <div
      class="hero-background"
      role="img"
      aria-label="Hundred Islands National Park, Alaminos, Pangasinan"
      :style="{
        backgroundImage: `
          linear-gradient(90deg, rgba(9, 30, 25, 0.68) 0%, rgba(9, 30, 25, 0.38) 58%, rgba(9, 30, 25, 0.12) 100%),
          linear-gradient(0deg, rgba(9, 30, 25, 0.36), transparent 44%),
          url('${heroImage}')
        `
      }"
    ></div>

    <div class="hero-content">
      <div class="hero-copy">
        <p class="eyebrow">
          EXPLORE THE PROVINCE
        </p>

        <h1>
          Where Islands, Heritage, and Culture Meet
        </h1>

        <p class="hero-description">
          Discover the breathtaking islands of Alaminos, beautiful coastlines, historic
          landmarks, and rich cultural traditions of Pangasinan. Experience the province's
          natural beauty and timeless heritage.
        </p>

        <a href="#destinations" class="hero-button">
          EXPLORE DESTINATIONS
          <span aria-hidden="true">→</span>
        </a>
      </div>
    </div>

    <p class="photo-credit">
      Photo:
      <a
        href="https://commons.wikimedia.org/wiki/File:Hundred_Islands_National_Park,_Pangasinan.jpg"
        target="_blank"
        rel="noreferrer"
      >Elmer nev valenzuela / Wikimedia Commons</a>
      ·
      <a href="https://creativecommons.org/licenses/by-sa/4.0/" target="_blank" rel="noreferrer">
        CC BY-SA 4.0
      </a>
    </p>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  min-height: 100vh;
  min-height: 100svh;
  display: flex;
  align-items: center;
  justify-content: flex-start;
  overflow: hidden;
  margin-top: -70px;
  padding: 100px max(24px, calc((100% - 1120px) / 2)) 96px;
  background: #183c33;
}

.hero-background {
  position: absolute;
  inset: 0;
  background-size: cover;
  background-position: center 52%;
  background-repeat: no-repeat;
  z-index: 0;
}

.hero-content {
  position: relative;
  z-index: 1;
  width: min(850px, 100%);
  color: #fffdf6;
  animation: rise-in 800ms ease both;
}

.hero-copy {
  max-width: 820px;
}

.eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  margin: 0 0 22px;
  padding: 8px 13px;
  border: 1px solid rgba(255, 255, 255, 0.42);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.12);
  color: #f3d89e;
  font-size: 0.76rem;
  font-weight: 800;
  letter-spacing: 0.16em;
  backdrop-filter: blur(8px);
}

h1 {
  max-width: 820px;
  margin: 0 0 22px;
  color: #fffdf6;
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(3rem, 6.8vw, 5.8rem);
  font-weight: 500;
  letter-spacing: -0.045em;
  line-height: 0.99;
  text-wrap: balance;
  text-shadow: 0 3px 24px rgba(0, 0, 0, 0.22);
}

.hero-description {
  max-width: 560px;
  margin: 0 0 32px;
  color: rgba(255, 253, 246, 0.9);
  font-size: clamp(1rem, 1.7vw, 1.16rem);
  line-height: 1.75;
}

.hero-button {
  display: inline-flex;
  align-items: center;
  gap: 16px;
  padding: 15px 22px;
  border: 1px solid rgba(255, 255, 255, 0.5);
  border-radius: 999px;
  background: rgba(248, 239, 216, 0.94);
  color: #173d32;
  font-weight: 700;
  text-decoration: none;
  box-shadow: 0 10px 30px rgba(6, 28, 22, 0.2);
  transition: background 180ms ease, transform 180ms ease, box-shadow 180ms ease;
}

.hero-button:hover {
  background: #fffaf0;
  box-shadow: 0 14px 34px rgba(6, 28, 22, 0.28);
  transform: translateY(-2px);
}

.hero-button span {
  color: #987638;
  font-size: 1.2rem;
  line-height: 1;
}

.photo-credit {
  position: absolute;
  right: max(20px, calc((100% - 1120px) / 2));
  bottom: 20px;
  z-index: 1;
  margin: 0;
  color: rgba(255, 253, 246, 0.82);
  font-size: 0.68rem;
  text-align: right;
  text-shadow: 0 1px 5px rgba(0, 0, 0, 0.65);
}

.photo-credit a {
  color: inherit;
  text-underline-offset: 3px;
}

.photo-credit a:hover {
  color: #f3d89e;
}

@keyframes rise-in {
  from {
    opacity: 0;
    transform: translateY(14px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 699px) {
  .hero {
    margin-top: -84px;
    padding: 120px 24px 100px;
    background-position: 55% center;
  }

  .hero-background {
    background-position: 55% center;
  }

  h1 {
    font-size: clamp(2.55rem, 11vw, 4rem);
  }

  .hero-description {
    max-width: 480px;
    font-size: 1rem;
  }

  .photo-credit {
    right: 20px;
    bottom: 14px;
    max-width: calc(100% - 40px);
    font-size: 0.62rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  .hero-content {
    animation: none;
  }
}
</style>
