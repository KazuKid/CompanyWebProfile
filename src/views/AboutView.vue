<template>
  <div class="page-container">
    <div class="page-header">
      <div class="container center fade-in">
        <h1>About Us</h1>
        <p class="subtitle">Integrity, Excellence, and Results since 1998.</p>
      </div>
    </div>

    <section class="section">
      <div class="container grid-2">
        <div class="fade-in">
          <h2 class="section-title">Our Firm's Philosophy</h2>
          <p class="lead">At Rusdi & Co., we believe that effective legal representation requires a profound understanding of not only the law but also the unique circumstances of each client.</p>
          <p>Founded on principles of uncompromising integrity and steadfast advocacy, our firm has successfully handled thousands of cases across a diverse spectrum of legal domains. We pride ourselves on offering bespoke solutions that minimize risk and maximize favorable outcomes.</p>
          <p>Our collaborative approach ensures that every client benefits from the collective knowledge and experience of our entire team. We are not just attorneys; we are strategic partners dedicated to your long-term success.</p>
        </div>
        <div class="image-stack fade-in" style="animation-delay: 0.2s;">
          <img src="https://images.unsplash.com/photo-1575505586569-646b2ca898fc?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Law Books" class="img-front rounded-image shadow-lg" />
        </div>
      </div>
    </section>

    <section class="section bg-light">
      <div class="container">
        <div class="center fade-in mb-xl">
          <h2 class="section-title center">Leadership & Partners</h2>
          <p class="subtitle">Meet the legal minds driving our success.</p>
        </div>

        <div class="team-grid fade-in" style="animation-delay: 0.3s;">
          <div class="team-card">
            <div class="team-photo photo-1"></div>
            <div class="team-info">
              <h3>Arthur Pendelton</h3>
              <span class="role">Founding Partner</span>
              <p>Over 30 years of experience in high-stakes corporate litigation and antitrust law.</p>
            </div>
          </div>
          <div class="team-card">
            <div class="team-photo photo-2"></div>
            <div class="team-info">
              <h3>Eleanor Vance</h3>
              <span class="role">Senior Partner</span>
              <p>Renowned expert in family law and certified mediator with a track record of amicable resolutions.</p>
            </div>
          </div>
          <div class="team-card">
            <div class="team-photo photo-3"></div>
            <div class="team-info">
              <h3>Marcus Thorne</h3>
              <span class="role">Managing Partner</span>
              <p>Specializes in intellectual property and tech-sector corporate governance.</p>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.page-container {
  padding-top: 80px; /* navbar offset */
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

.grid-2 {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-2xl);
  align-items: center;
}

.section-title {
  position: relative;
  padding-bottom: 1rem;
  margin-bottom: var(--spacing-md);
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

.center .section-title::after {
  left: 50%;
  transform: translateX(-50%);
}

.lead {
  font-size: 1.2rem;
  font-weight: 500;
  color: var(--color-primary-light);
  line-height: 1.6;
}

.bg-light {
  background-color: var(--color-bg-white);
  border-top: 1px solid rgba(0,0,0,0.05);
}

.mb-xl { margin-bottom: var(--spacing-xl); }

.rounded-image {
  border-radius: var(--radius-lg);
  width: 100%;
}

.shadow-lg {
  box-shadow: 0 20px 40px rgba(0,0,0,0.15);
}

.team-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--spacing-lg);
}

.team-card {
  background: var(--color-bg-light);
  border-radius: var(--radius-md);
  overflow: hidden;
  box-shadow: 0 4px 10px rgba(0,0,0,0.05);
  transition: transform var(--transition-normal);
  border: 1px solid rgba(0,0,0,0.05);
}

.team-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 30px rgba(0,0,0,0.1);
}

.team-photo {
  height: 250px;
  background-size: cover;
  background-position: top center;
  border-bottom: 3px solid var(--color-accent);
}

.photo-1 { background-image: url('https://images.unsplash.com/photo-1560250097-0b93528c311a?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80'); }
.photo-2 { background-image: url('https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80'); }
.photo-3 { background-image: url('https://images.unsplash.com/photo-1519085360753-af0119f7cbe7?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80'); }

.team-info {
  padding: var(--spacing-lg);
}

.team-info h3 {
  margin-bottom: 5px;
  font-size: 1.25rem;
}

.role {
  display: inline-block;
  color: var(--color-accent);
  font-weight: 600;
  font-size: 0.875rem;
  margin-bottom: var(--spacing-md);
  text-transform: uppercase;
  letter-spacing: 1px;
}

.team-info p {
  font-size: 0.95rem;
  color: var(--color-text-muted);
  margin: 0;
}

@media (max-width: 900px) {
  .grid-2 {
    grid-template-columns: 1fr;
  }
  .team-grid {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 600px) {
  .team-grid {
    grid-template-columns: 1fr;
  }
}
</style>
