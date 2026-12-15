<template>
  <section id="culture" class="culture-section">

    <div class="container culture-content">

      <div>

        <p class="eyebrow">
          HERITAGE & CULTURE
        </p>

        <h2>
          Experience the Spirit of Pangasinan
        </h2>

        <p>
          Pangasinan is home to diverse traditions,
          local communities, historic landmarks,
          delicious cuisine, and beautiful natural landscapes.
        </p>

        <p>
          Our tourism platform connects visitors with
          the province's heritage while promoting
          responsible and sustainable tourism.
        </p>

        <a href="#destinations" class="button">
          Start Exploring
        </a>

      </div>

    </div>

  </section>
</template>

<style scoped>
.culture-section {
  padding: 72px 0;
  background: transparent;
  color: var(--text);
  scroll-margin-top: 16px;
}

.container {
  width: min(1120px, calc(100% - 32px));
  margin: auto;
}

.culture-content {
  max-width: 1040px;
  padding: clamp(28px, 5vw, 56px);
  border: 1px solid var(--glass-panel-border);
  border-radius: var(--glass-panel-radius);
  background: var(--glass-panel-fill);
  box-shadow: var(--glass-panel-shadow);
  backdrop-filter: blur(var(--glass-panel-blur));
  -webkit-backdrop-filter: blur(var(--glass-panel-blur));
}

.eyebrow {
  color: var(--primary);
  font-size: 0.8rem;
  font-weight: 800;
  letter-spacing: 0.12em;
}

h2 {
  margin: 0 0 14px;
  color: var(--text);
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(2.2rem, 5vw, 3.8rem);
  font-weight: 500;
  letter-spacing: -0.035em;
  line-height: 1.08;
}

.culture-section p {
  color: var(--muted);
}

.button {
  display: inline-block;
  margin-top: 15px;
  padding: 13px 20px;
  border: 1px solid var(--glass-panel-border);
  border-radius: 999px;
  background: rgba(255, 250, 240, 0.94);
  color: #123f34;
  text-decoration: none;
  font-weight: 700;
  transition: background 180ms ease, transform 180ms ease;
}

.button:hover {
  background: #fff;
  transform: translateY(-2px);
}

</style>