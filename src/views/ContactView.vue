<template>
  <div class="page-container">
    <div class="page-header">
      <div class="container center fade-in">
        <h1>Contact Us</h1>
        <p class="subtitle">We're here to defend you. Let's discuss your case.</p>
      </div>
    </div>

    <section class="section">
      <div class="container contact-grid fade-in">
        
        <div class="contact-info">
          <h2 class="section-title">Get In Touch</h2>
          <p class="lead">Schedule a confidential consultation with one of our specialized attorneys today.</p>
          
          <div class="info-item">
            <span class="material-icons">location_on</span>
            <div>
              <h3>Headquarters</h3>
              <p>123 Legal Avenue, Suite 400<br>Metropolis, NY 10012</p>
            </div>
          </div>
          
          <div class="info-item">
            <span class="material-icons">phone</span>
            <div>
              <h3>Phone</h3>
              <p>(555) 123-4567<br><span class="muted">Available Mon-Fri, 8AM - 6PM</span></p>
            </div>
          </div>
          
          <div class="info-item">
            <span class="material-icons">email</span>
            <div>
              <h3>Email</h3>
              <p>info@rusdilaw.com</p>
            </div>
          </div>
        </div>

        <div class="contact-form">
          <h2 class="form-title">Send a Secure Message</h2>
          <form @submit.prevent="submitForm">
            <div class="form-group">
              <label for="name">Full Name</label>
              <input type="text" id="name" v-model="form.name" required placeholder="John Doe">
            </div>
            
            <div class="form-group">
              <label for="email">Email Address</label>
              <input type="email" id="email" v-model="form.email" required placeholder="john@example.com">
            </div>
            
            <div class="form-group">
              <label for="phone">Phone Number</label>
              <input type="tel" id="phone" v-model="form.phone" placeholder="(555) 000-0000">
            </div>
            
            <div class="form-group">
              <label for="message">Brief Description of Your Case</label>
              <textarea id="message" v-model="form.message" rows="5" required placeholder="Please provide brief details. Do not include sensitive information."></textarea>
            </div>
            
            <button type="submit" class="btn btn-primary w-100">Request Consultation</button>
            <p v-if="successMsg" class="success-msg">{{ successMsg }}</p>
          </form>
        </div>

      </div>
    </section>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: ''
})

const successMsg = ref('')

const submitForm = () => {
  // Simulate form submission
  setTimeout(() => {
    successMsg.value = 'Your message has been received. Our team will contact you shortly.'
    form.value = { name: '', email: '', phone: '', message: '' }
    
    setTimeout(() => {
      successMsg.value = ''
    }, 5000)
  }, 1000)
}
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

.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-2xl);
  align-items: flex-start;
}

.section-title {
  margin-bottom: var(--spacing-md);
  position: relative;
  padding-bottom: 0.5rem;
}

.section-title::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 50px;
  height: 3px;
  background-color: var(--color-accent);
}

.lead {
  font-size: 1.125rem;
  color: var(--color-text-muted);
  margin-bottom: var(--spacing-xl);
}

.info-item {
  display: flex;
  gap: var(--spacing-md);
  margin-bottom: var(--spacing-lg);
}

.info-item .material-icons {
  font-size: 32px;
  color: var(--color-accent);
  margin-top: 5px;
}

.info-item h3 {
  font-size: 1.125rem;
  margin-bottom: 5px;
  color: var(--color-primary);
}

.info-item p {
  color: var(--color-text-muted);
  margin: 0;
}

.muted {
  font-size: 0.875rem;
  opacity: 0.8;
}

.contact-form {
  background-color: var(--color-bg-white);
  padding: var(--spacing-xl);
  border-radius: var(--radius-md);
  box-shadow: 0 10px 30px rgba(0,0,0,0.08);
  border: 1px solid rgba(0,0,0,0.05);
}

.form-title {
  margin-bottom: var(--spacing-lg);
  font-size: 1.5rem;
  color: var(--color-primary);
  text-align: center;
}

.form-group {
  margin-bottom: var(--spacing-md);
}

label {
  display: block;
  font-weight: 600;
  margin-bottom: 5px;
  font-size: 0.875rem;
  color: var(--color-primary-light);
}

input, textarea {
  width: 100%;
  padding: 12px 16px;
  border: 1px solid #E2E8F0;
  border-radius: var(--radius-sm);
  font-family: var(--font-body);
  font-size: 1rem;
  transition: border-color var(--transition-fast), box-shadow var(--transition-fast);
  background-color: #F8FAFC;
}

input:focus, textarea:focus {
  outline: none;
  border-color: var(--color-accent);
  box-shadow: 0 0 0 3px rgba(212, 175, 55, 0.2);
  background-color: var(--color-bg-white);
}

.w-100 {
  width: 100%;
}

.success-msg {
  margin-top: var(--spacing-md);
  color: #10B981;
  background-color: #ECFDF5;
  padding: 10px;
  border-radius: var(--radius-sm);
  text-align: center;
  font-size: 0.875rem;
  font-weight: 500;
}

@media (max-width: 900px) {
  .contact-grid {
    grid-template-columns: 1fr;
  }
}
</style>
