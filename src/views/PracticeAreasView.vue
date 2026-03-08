<template>
  <div class="page-container">
    <div class="page-header">
      <div class="container center fade-in">
        <h1>Practice Areas</h1>
        <p class="subtitle">Specialized knowledge. Unparalleled strategy.</p>
      </div>
    </div>

    <section class="section bg-light">
      <div class="container">
        <div class="auto-grid fade-in">
          <ServiceCard 
            title="Corporate Law" 
            description="Comprehensive services covering formation, governance, M&A, and regulatory compliance for businesses of all sizes."
          />
          <ServiceCard 
            title="Civil Litigation" 
            description="Fierce advocacy in state and federal courts. We handle contract disputes, torts, and complex class actions."
          />
          <ServiceCard 
            title="Family Law" 
            description="Discreet and compassionate handling of divorces, child custody, alimony, and prenuptial agreements."
          />
          <ServiceCard 
            title="Intellectual Property" 
            description="Protecting your creative assets through trademarks, copyrights, patents, and aggressive infringement litigation."
          />
          <ServiceCard 
            title="Real Estate" 
            description="Facilitating commercial and residential transactions, zoning issues, and landlord-tenant dispute resolution."
          />
          <ServiceCard 
            title="Employment Law" 
            description="Representing employers and employees in cases involving discrimination, wrongful termination, and wage disputes."
          />
          <ServiceCard 
            title="Estate Planning" 
            description="Securing your legacy with meticulously drafted wills, trusts, and proficient probate administration."
          />
          <ServiceCard 
            title="Criminal Defense" 
            description="Vigorous defense against white-collar crimes, misdemeanors, and serious felonies to protect your freedom."
          />
        </div>
      </div>
    </section>

    <!-- Consultation Banner -->
    <section class="section dark-banner">
      <div class="container center fade-in">
        <h2>Unsure Which Area Fits Your Case?</h2>
        <p>Our intake specialists are ready to listen and direct you to the right attorney.</p>
        <router-link to="/contact" class="btn btn-accent mt-md">Contact Us Now</router-link>
      </div>
    </section>
  </div>
</template>

<script setup>
import ServiceCard from '../components/ServiceCard.vue'
</script>

<style scoped>
.page-container {
  padding-top: 80px;
}

.page-header {
  background-color: var(--color-primary);
  color: var(--color-text-light);
  padding: 100px 0;
  text-align: center;
  border-bottom: 4px solid var(--color-accent);
}

.page-header h1 {
  color: var(--color-bg-white);
  font-size: 3.5rem;
  margin-bottom: var(--spacing-sm);
}

.subtitle {
  font-size: 1.25rem;
  color: var(--color-accent);
  opacity: 0.9;
}

.bg-light {
  background-color: var(--color-bg-light);
}

.auto-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: var(--spacing-lg);
}

.dark-banner {
  background-color: var(--color-primary-light);
  color: var(--color-text-light);
  padding: var(--spacing-xl) 0;
}

.dark-banner h2 {
  color: var(--color-bg-white);
  margin-bottom: var(--spacing-sm);
}

.dark-banner p {
  font-size: 1.125rem;
  color: var(--color-text-muted);
}

.mt-md {
  margin-top: var(--spacing-md);
}

.btn-accent {
  background-color: var(--color-accent);
  color: var(--color-primary);
}

.btn-accent:hover {
  background-color: var(--color-accent-hover);
}
</style>
