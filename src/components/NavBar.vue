<template>
  <header class="navbar" :class="{ 'navbar-scrolled': isScrolled }">
    <div class="container nav-container">
      <router-link to="/" class="brand">
        <span class="brand-name">Rusdi & Co.</span>
        <span class="brand-tagline">Attorneys at Law</span>
      </router-link>

      <button class="mobile-toggle" @click="toggleMobileMenu" aria-label="Toggle Menu">
        <span class="bar" :class="{ 'bar-open': isMobileMenuOpen }"></span>
        <span class="bar" :class="{ 'bar-open': isMobileMenuOpen }"></span>
        <span class="bar" :class="{ 'bar-open': isMobileMenuOpen }"></span>
      </button>

      <nav class="nav-links" :class="{ 'nav-links-open': isMobileMenuOpen }">
        <router-link to="/" class="nav-link" @click="closeMobileMenu">Home</router-link>
        <router-link to="/about" class="nav-link" @click="closeMobileMenu">About Us</router-link>
        <router-link to="/practice-areas" class="nav-link" @click="closeMobileMenu">Practice Areas</router-link>
        <router-link to="/contact" class="nav-link btn btn-primary" @click="closeMobileMenu">Consultation</router-link>
      </nav>
    </div>
  </header>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 80px;
  background-color: transparent;
  z-index: 1000;
  transition: all var(--transition-normal);
}

.navbar-scrolled {
  background-color: var(--color-primary);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  height: 70px;
}

.nav-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 100%;
}

.brand {
  display: flex;
  flex-direction: column;
}

.brand-name {
  font-family: var(--font-heading);
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--color-accent);
  line-height: 1;
}

.navbar-scrolled .brand-name {
  color: var(--color-accent);
}

.brand-tagline {
  font-size: 0.75rem;
  color: var(--color-text-light);
  letter-spacing: 1px;
  text-transform: uppercase;
  margin-top: 2px;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: var(--spacing-lg);
}

.nav-link {
  color: var(--color-text-light);
  font-weight: 500;
  position: relative;
}

.navbar:not(.navbar-scrolled) .nav-link:not(.btn) {
  text-shadow: 0 2px 4px rgba(0,0,0,0.5);
}

.nav-link:not(.btn)::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 0;
  height: 2px;
  background-color: var(--color-accent);
  transition: width var(--transition-fast);
}

.nav-link:not(.btn):hover::after,
.nav-link.router-link-exact-active:not(.btn)::after {
  width: 100%;
}

.nav-link.router-link-exact-active {
  color: var(--color-accent);
}

.mobile-toggle {
  display: none;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.5rem;
  z-index: 1001;
}

.bar {
  display: block;
  width: 25px;
  height: 2px;
  background-color: var(--color-accent);
  margin: 5px 0;
  transition: all var(--transition-fast);
}

@media (max-width: 768px) {
  .mobile-toggle {
    display: block;
  }

  .nav-links {
    position: fixed;
    top: 0;
    right: -100%;
    width: 80%;
    max-width: 300px;
    height: 100vh;
    background-color: var(--color-primary);
    flex-direction: column;
    justify-content: center;
    align-items: flex-start;
    padding: var(--spacing-2xl);
    transition: right var(--transition-normal);
    box-shadow: -5px 0 15px rgba(0,0,0,0.1);
  }

  .nav-links-open {
    right: 0;
  }

  .nav-link {
    font-size: 1.25rem;
  }

  .bar-open:nth-child(1) {
    transform: translateY(7px) rotate(45deg);
  }
  .bar-open:nth-child(2) {
    opacity: 0;
  }
  .bar-open:nth-child(3) {
    transform: translateY(-7px) rotate(-45deg);
  }
}
</style>
