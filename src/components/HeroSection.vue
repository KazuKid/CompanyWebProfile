<template>
  <section class="hero">
    <div class="hero-overlay"></div>
    <div class="container hero-content">
      <div class="hero-text">
        <h1 class="slide-up">Defending Your Rights With Relentless Precision</h1>
        <p class="slide-up" style="animation-delay: 0.2s;">
          When everything is on the line, you need dedicated legal representation. 
          Our elite team of attorneys is committed to securing the best possible outcome for your case.
        </p>
        <div class="hero-actions slide-up" style="animation-delay: 0.4s;">
          <router-link to="/contact" class="btn btn-primary">Free Consultation</router-link>
          <router-link to="/practice-areas" class="btn btn-outline" style="color: white; border-color: white;">Our Expertise</router-link>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  height: 100vh;
  min-height: 600px;
  display: flex;
  align-items: center;
  background-image: url('https://images.unsplash.com/photo-1589829085413-56de8ae18c73?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80');
  background-size: cover;
  background-position: center;
  background-attachment: fixed;
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to right, rgba(15, 23, 42, 0.9) 0%, rgba(15, 23, 42, 0.6) 100%);
}

.hero-content {
  position: relative;
  z-index: 2;
  height: 100%;
  display: flex;
  align-items: center;
  padding-top: 80px; /* Offset for navbar */
}

.hero-text {
  max-width: 700px;
}

.hero h1 {
  color: var(--color-bg-white);
  margin-bottom: var(--spacing-md);
  text-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
}

.hero p {
  color: var(--color-text-light);
  font-size: 1.25rem;
  margin-bottom: var(--spacing-xl);
  line-height: 1.8;
  opacity: 0.9;
}

.hero-actions {
  display: flex;
  gap: var(--spacing-md);
}

@media (max-width: 768px) {
  .hero-text {
    text-align: center;
  }
  
  .hero p {
    font-size: 1.125rem;
  }
  
  .hero-actions {
    flex-direction: column;
    align-items: center;
  }
  
  .hero-actions .btn {
    width: 100%;
    max-width: 300px;
  }
}
</style>
