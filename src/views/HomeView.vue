<template>
  <div>
    <HeroSection />

    <!-- Intro Section -->
    <section class="section about-intro">
      <div class="container intro-grid">
        <div class="intro-content fade-in">
          <h2 class="section-title">A Legacy of Excellence</h2>
          <p class="lead-text">
            For over two decades, Rusdi & Co. has stood as a pillar of unwavering legal support. 
            We blend traditional legal excellence with innovative strategies to protect what matters most to you.
          </p>
          <p>
            Whether you are navigating a complex corporate dispute, seeking justice in a personal injury claim, 
            or require sophisticated estate planning, our attorneys bring deep expertise and steadfast commitment 
            to every case. We don't just represent clients; we champion their causes.
          </p>
          <router-link to="/about" class="btn btn-outline" style="margin-top: 1rem;">Learn More About Us</router-link>
        </div>
        <div class="intro-image fade-in" style="animation-delay: 0.3s;">
          <img src="https://images.unsplash.com/photo-1505664173615-04fe922005cb?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" alt="Law Firm Office" class="rounded-image" />
        </div>
      </div>
    </section>

    <!-- Core Practices Section -->
    <section class="section bg-light">
      <div class="container">
        <div class="section-header center mb-xl fade-in">
          <h2 class="section-title">Our Practice Areas</h2>
          <p class="section-subtitle">Comprehensive legal solutions tailored to your unique challenges.</p>
        </div>

        <div class="grid-3 fade-in" style="animation-delay: 0.2s;">
          <ServiceCard 
            title="Corporate Law" 
            description="Navigating complex business transactions, mergers, acquisitions, and comprehensive corporate governance."
          />
          <ServiceCard 
            title="Civil Litigation" 
            description="Aggressive representation in courts to resolve disputes efficiently and favorably."
          />
          <ServiceCard 
            title="Family Law" 
            description="Compassionate legal support for divorces, child custody, and complex family transitions."
          />
        </div>

        <div class="center mt-xl">
          <router-link to="/practice-areas" class="btn btn-primary">View All Practice Areas</router-link>
        </div>
      </div>
    </section>

    <!-- Call to Action -->
    <section class="section cta-section">
      <div class="cta-overlay"></div>
      <div class="container cta-container fade-in">
        <h2>Ready to Protect Your Interests?</h2>
        <p>Schedule a confidential consultation with our seasoned attorneys today. Your path to resolution starts here.</p>
        <router-link to="/contact" class="btn btn-accent mt-lg">Request Consultation</router-link>
      </div>
    </section>
  </div>
</template>

<script setup>
import HeroSection from '../components/HeroSection.vue'
import ServiceCard from '../components/ServiceCard.vue'
</script>

<style scoped>
.about-intro {
  padding-top: var(--spacing-2xl);
}

.intro-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-2xl);
  align-items: center;
}

.section-title {
  margin-bottom: var(--spacing-md);
  position: relative;
  padding-bottom: 1rem;
}

.section-title::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 60px;
  height: 3px;
  background-color: var(--color-accent);
}

.center.section-title::after {
  left: 50%;
  transform: translateX(-50%);
}

.section-header.center {
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.section-subtitle {
  color: var(--color-text-muted);
  font-size: 1.125rem;
  max-width: 600px;
}

.mb-xl { margin-bottom: var(--spacing-xl); }
.mt-xl { margin-top: var(--spacing-xl); }
.mt-lg { margin-top: var(--spacing-lg); }

.lead-text {
  font-size: 1.25rem;
  font-weight: 500;
  color: var(--color-primary-light);
  line-height: 1.6;
}

.rounded-image {
  border-radius: var(--radius-lg);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  border: 1px solid rgba(0,0,0,0.05);
}

.bg-light {
  background-color: var(--color-bg-white);
  border-top: 1px solid rgba(0,0,0,0.05);
}

.grid-3 {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--spacing-lg);
}

.cta-section {
  position: relative;
  background-image: url('https://images.unsplash.com/photo-1450101499163-c8848c66ca85?ixlib=rb-4.0.3&auto=format&fit=crop&w=2000&q=80');
  background-size: cover;
  background-position: center;
  background-attachment: fixed;
  padding: 100px 0;
  text-align: center;
}

.cta-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(15, 23, 42, 0.85); /* Navy overlay */
}

.cta-container {
  position: relative;
  z-index: 2;
  color: var(--color-text-light);
}

.cta-container h2 {
  color: var(--color-bg-white);
  margin-bottom: var(--spacing-md);
  text-shadow: 0 2px 4px rgba(0,0,0,0.3);
}

.cta-container p {
  font-size: 1.25rem;
  max-width: 700px;
  margin: 0 auto;
}

.btn-accent {
  background-color: var(--color-accent);
  color: var(--color-primary);
  font-size: 1.125rem;
  padding: 1rem 2rem;
}

.btn-accent:hover {
  background-color: var(--color-accent-hover);
  transform: translateY(-3px);
  box-shadow: 0 10px 20px rgba(212, 175, 55, 0.3);
}

@media (max-width: 900px) {
  .intro-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-xl);
  }
  
  .intro-image {
    order: -1; /* image on top for mobile */
  }

  .grid-3 {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 600px) {
  .grid-3 {
    grid-template-columns: 1fr;
  }
}
</style>
