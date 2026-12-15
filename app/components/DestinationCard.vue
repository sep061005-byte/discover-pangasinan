<script setup>
defineProps({
  name: String,
  location: String,
  description: String,
  image: String
})
</script>

<template>
  <article class="destination-card">

    <div class="destination-image">
      <img
        :src="image"
        :alt="`${name} in ${location}`"
        loading="lazy"
      />
    </div>

    <div class="card-content">

      <p class="location">
        {{ location }}
      </p>

      <h3>
        {{ name }}
      </h3>

      <p>
        {{ description }}
      </p>

      <a href="#about" class="learn-more">
        Learn more →
      </a>

    </div>

  </article>
</template>

<style scoped>
.destination-card {
  background: var(--glass-fill);
  border: 1px solid var(--glass-border);
  border-radius: 18px;
  overflow: hidden;
  box-shadow: var(--glass-shadow);
  backdrop-filter: blur(var(--glass-blur));
  transition: transform 220ms ease, box-shadow 220ms ease;
}

.destination-card:hover {
  box-shadow: 0 18px 40px rgba(29, 56, 49, 0.14);
  transform: translateY(-4px);
}

.destination-image {
  width: 100%;
  height: 220px;
  overflow: hidden;
}

.destination-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.card-content {
  padding: 24px;
}

.location {
  margin-bottom: 5px;
  color: var(--primary);
  font-size: 0.85rem;
  font-weight: 800;
  text-transform: uppercase;
}

h3 {
  margin: 0 0 10px;
  font-size: 1.5rem;
}

.card-content p {
  color: var(--muted);
}

.learn-more {
  display: inline-block;
  margin-top: 8px;
  color: var(--primary);
  font-weight: 700;
  text-decoration: none;
  text-underline-offset: 4px;
}

.learn-more:hover {
  text-decoration: underline;
}
</style>