<template>
  <header class="navbar">
    <div class="nav-container">

      <!-- Logo -->
      <NuxtLink to="/" class="logo">
        PANGASINAN
      </NuxtLink>

      <!-- Navigation -->
      <nav aria-label="Main navigation">
        <NuxtLink to="/">
          Home
        </NuxtLink>

        <NuxtLink to="/#destinations">
          Destinations
        </NuxtLink>

        <NuxtLink to="/#culture">
          Culture
        </NuxtLink>

        <NuxtLink to="/#about">
          About
        </NuxtLink>

        <NuxtLink to="/contact">
          Contact
        </NuxtLink>
      </nav>

    </div>
  </header>
</template>

<style scoped>
.navbar {
  position: sticky;
  top: 0;
  z-index: 1000;
  width: 100%;
  background: rgba(18, 51, 42, 0.64);
  border-bottom: 1px solid rgba(255, 255, 255, 0.16);
  box-shadow: 0 10px 30px rgba(11, 30, 24, 0.08);
  backdrop-filter: blur(18px);
  -webkit-backdrop-filter: blur(18px);
}

.nav-container {
  width: min(1120px, calc(100% - 32px));
  min-height: 70px;
  margin: auto;
  display: flex;
  align-items: center;
  justify-content: space-between;

  gap: 20px;
}

/* Logo */
.logo {
  color: #fffaf0;
  font-family: Georgia, "Times New Roman", serif;
  font-size: 1.05rem;
  font-weight: 600;
  text-decoration: none;
  white-space: nowrap;
  letter-spacing: 0.16em;
}

/* Navigation */
nav {
  display: flex;
  align-items: center;

  gap: 24px;
}

nav a {
  position: relative;
  color: rgba(255, 250, 240, 0.9);
  font-size: 0.95rem;
  font-weight: 600;
  text-decoration: none;
  transition:
    color 0.2s ease,
    transform 0.2s ease;
}

nav a::after {
  position: absolute;
  right: 0;
  bottom: -7px;
  left: 0;
  height: 1px;
  background: currentColor;
  content: "";
  opacity: 0;
  transform: scaleX(0.55);
  transition: opacity 0.2s ease, transform 0.2s ease;
}

/* Hover */
nav a:hover,
.navbar nav a.router-link-exact-active[href$="/"],
.navbar nav a.router-link-exact-active[href$="/contact"] {
  color: #f3d89e;
}

nav a:hover::after,
.navbar nav a.router-link-exact-active[href$="/"]::after,
.navbar nav a.router-link-exact-active[href$="/contact"]::after {
  opacity: 0.9;
  transform: scaleX(1);
}

nav a:hover {
  transform: translateY(-1px);
}

nav a:active {
  color: #ffe8b5;
  transform: scale(0.97);
}

/* Keyboard accessibility */
nav a:focus-visible {
  outline: 3px solid #f4b942;
  outline-offset: 4px;
  border-radius: 4px;
}

/* Mobile */
@media (max-width: 699px) {
  .nav-container {
    min-height: 84px;
    flex-direction: column;
    justify-content: center;
    gap: 3px;
    padding: 8px 0;
  }

  .logo {
    font-size: 0.8rem;
  }

  nav {
    gap: 12px;
    flex-wrap: wrap;
    justify-content: center;
  }

  nav a {
    font-size: 0.72rem;
  }
}

@media (max-width: 360px) {
  nav {
    gap: 8px;
  }

  nav a {
    font-size: 0.68rem;
  }
}
</style>