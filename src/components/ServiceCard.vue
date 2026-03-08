<template>
  <div class="service-card">
    <div class="icon-wrapper">
      <span class="material-icons">{{ icon }}</span>
    </div>
    <h3 class="service-title">{{ title }}</h3>
    <p class="service-desc">{{ description }}</p>
    <router-link to="/practice-areas" class="learn-more">
      Learn More 
      <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="5" y1="12" x2="19" y2="12"></line><polyline points="12 5 19 12 12 19"></polyline></svg>
    </router-link>
  </div>
</template>

<script setup>
defineProps({
  title: {
    type: String,
    required: true
  },
  description: {
    type: String,
    required: true
  },
  icon: {
    type: String,
    default: 'balance'
  }
})
</script>

<style scoped>
.service-card {
  background-color: var(--color-bg-white);
  padding: var(--spacing-xl);
  border-radius: var(--radius-md);
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
  border: 1px solid rgba(0, 0, 0, 0.05);
  transition: all var(--transition-normal);
  height: 100%;
  display: flex;
  flex-direction: column;
}

.service-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.1);
  border-color: var(--color-accent);
}

.icon-wrapper {
  width: 64px;
  height: 64px;
  background-color: var(--color-primary-light);
  color: var(--color-accent);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: var(--spacing-md);
  font-size: 24px;
  transition: all var(--transition-normal);
}

.service-card:hover .icon-wrapper {
  background-color: var(--color-accent);
  color: var(--color-primary);
}

.service-title {
  margin-bottom: var(--spacing-sm);
  color: var(--color-primary);
}

.service-desc {
  color: var(--color-text-muted);
  flex-grow: 1;
}

.learn-more {
  display: flex;
  align-items: center;
  gap: 8px;
  color: var(--color-primary);
  font-weight: 600;
  margin-top: var(--spacing-md);
  text-transform: uppercase;
  font-size: 0.875rem;
  letter-spacing: 1px;
}

.learn-more svg {
  transition: transform var(--transition-fast);
}

.learn-more:hover {
  color: var(--color-accent);
}

.learn-more:hover svg {
  transform: translateX(5px);
}
</style>
