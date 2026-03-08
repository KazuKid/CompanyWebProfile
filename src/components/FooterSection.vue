<template>
  <footer class="footer">
    <div class="container footer-grid">
      <div class="footer-brand fade-in">
        <h2 class="brand-name">Rusdi & Co.</h2>
        <p class="brand-desc">
          Providing exceptional legal representation with integrity and dedication. Over 25 years of combined experience protecting your rights.
        </p>
      </div>

      <div class="footer-links fade-in" style="animation-delay: 0.2s;">
        <h3 class="footer-heading">Quick Links</h3>
        <ul>
          <li><router-link to="/">Home</router-link></li>
          <li><router-link to="/about">About Us</router-link></li>
          <li><router-link to="/practice-areas">Practice Areas</router-link></li>
          <li><router-link to="/contact">Contact</router-link></li>
        </ul>
      </div>

      <div class="footer-contact fade-in" style="animation-delay: 0.4s;">
        <h3 class="footer-heading">Contact Us</h3>
        <p>123 Legal Avenue, Suite 400<br>Metropolis, NY 10012</p>
        <p>Phone: (555) 123-4567<br>Email: info@rusdilaw.com</p>
      </div>
    </div>
    
    <div class="footer-bottom">
      <div class="container footer-bottom-inner">
        <p>&copy; {{ new Date().getFullYear() }} Rusdi & Co. Law Firm. All Rights Reserved.</p>
        <p class="disclaimer">
          The information on this website is for general information purposes only. Nothing on this site should be taken as legal advice for any individual case or situation.
        </p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background-color: var(--color-primary);
  color: var(--color-text-light);
  padding-top: var(--spacing-2xl);
  border-top: 4px solid var(--color-accent);
}

.footer-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: var(--spacing-xl);
  margin-bottom: var(--spacing-2xl);
}

.brand-name {
  color: var(--color-accent);
  margin-bottom: var(--spacing-md);
  font-size: 2rem;
}

.brand-desc {
  color: var(--color-text-muted);
  max-width: 400px;
}

.footer-heading {
  color: var(--color-bg-white);
  font-size: 1.25rem;
  margin-bottom: var(--spacing-lg);
  position: relative;
  padding-bottom: 0.5rem;
}

.footer-heading::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 40px;
  height: 2px;
  background-color: var(--color-accent);
}

.footer-links ul {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}

.footer-links a {
  color: var(--color-text-muted);
  transition: color var(--transition-fast);
}

.footer-links a:hover {
  color: var(--color-accent);
  padding-left: 5px;
}

.footer-contact p {
  color: var(--color-text-muted);
  margin-bottom: var(--spacing-sm);
}

.footer-bottom {
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  padding: var(--spacing-lg) 0;
  background-color: var(--color-primary-light);
}

.footer-bottom-inner {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: var(--spacing-md);
}

.footer-bottom p {
  margin: 0;
  font-size: 0.875rem;
  color: var(--color-text-muted);
}

.disclaimer {
  max-width: 800px;
  font-size: 0.75rem !important;
  opacity: 0.7;
}

@media (max-width: 768px) {
  .footer-grid {
    grid-template-columns: 1fr;
    gap: var(--spacing-lg);
  }
}
</style>
