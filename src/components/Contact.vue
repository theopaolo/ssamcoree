<script setup>
const contactImage = new URL('../assets/food/food3.png', import.meta.url).href;
</script>

<template>
  <section class="contact" id="contact">
    <div class="contact-container">
      <div class="contact-content">
        <div class="contact-info">
          <h2 class="section-title">Contactez-nous</h2>
          <p class="contact-description">
            Vous avez des questions sur nos plats ou souhaitez passer commande ?
            N'hésitez pas à nous contacter !
          </p>

          <div class="contact-methods">
            <a href="tel:0600000000" class="contact-method">
              <span class="contact-icon">📞</span>
              <div class="contact-details">
                <span class="contact-label">Téléphone</span>
                <span class="contact-value">06.00.00.00.00</span>
              </div>
            </a>

            <a href="mailto:contact@ssamcoree.com" class="contact-method">
              <span class="contact-icon">✉️</span>
              <div class="contact-details">
                <span class="contact-label">Email</span>
                <span class="contact-value">contact@ssamcoree.com</span>
              </div>
            </a>
          </div>

          <div class="social-links">
            <a href="#" class="social-link" aria-label="Instagram">
              <span>📷</span> Instagram
            </a>
            <a href="#" class="social-link" aria-label="WhatsApp">
              <span>💬</span> WhatsApp
            </a>
          </div>
        </div>

        <div class="contact-image-wrapper">
          <img
            :src="contactImage"
            alt="Plats coréens délicieux"
            class="contact-image"
            loading="lazy"
          />
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact {
  background-color: var(--color-primary);
  position: relative;
}

.contact-container {
  max-width: var(--container-max-width);
  margin: 0 auto;
  padding: 0 var(--container-padding);
}

.contact-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-4xl);
  align-items: center;
}

.section-title {
  font-size: var(--font-size-2xl);
  color: var(--color-text-dark);
  margin-bottom: var(--space-md);
}

.contact-description {
  font-size: var(--font-size-md);
  color: var(--color-text-dark);
  line-height: var(--line-height-loose);
  margin-bottom: var(--space-2xl);
  opacity: 0.9;
}

.contact-methods {
  display: flex;
  flex-direction: column;
  gap: var(--space-lg);
  margin-bottom: var(--space-2xl);
}

.contact-method {
  display: flex;
  align-items: center;
  gap: var(--space-md);
  padding: var(--space-lg);
  background-color: var(--color-bg-white);
  border-radius: var(--border-radius-lg);
  transition: transform var(--transition-base), box-shadow var(--transition-base);
  border: var(--border-width-medium) solid transparent;
}

.contact-method:hover {
  transform: translateX(8px);
  box-shadow: var(--shadow-lg);
  border-color: var(--color-accent);
}

.contact-icon {
  font-size: var(--font-size-2xl);
  flex-shrink: 0;
}

.contact-details {
  display: flex;
  flex-direction: column;
  gap: var(--space-xs);
}

.contact-label {
  font-size: var(--font-size-sm);
  color: var(--color-text-gray);
  font-weight: var(--font-weight-semibold);
}

.contact-value {
  font-size: var(--font-size-lg);
  color: var(--color-text-dark);
  font-weight: var(--font-weight-bold);
}

.social-links {
  display: flex;
  gap: var(--space-md);
}

.social-link {
  display: flex;
  align-items: center;
  gap: var(--space-sm);
  padding: var(--space-sm) var(--space-lg);
  background-color: var(--color-text-dark);
  color: var(--color-bg-white);
  font-weight: var(--font-weight-semibold);
  border-radius: var(--border-radius-full);
  transition: all var(--transition-base);
}

.social-link:hover {
  background-color: var(--color-accent);
  transform: translateY(-2px);
}

.contact-image-wrapper {
  position: relative;
}

.contact-image {
  width: 100%;
  height: auto;
  border-radius: var(--border-radius-lg);
  box-shadow: var(--shadow-xl);
}

/* Tablet */
@media (max-width: 1023px) {
  .contact-content {
    grid-template-columns: 1fr;
    gap: var(--space-2xl);
  }
}

/* Mobile */
@media (max-width: 767px) {
  .contact-methods {
    gap: var(--space-md);
  }

  .contact-method {
    padding: var(--space-md);
  }

  .social-links {
    flex-direction: column;
  }

  .social-link {
    justify-content: center;
  }
}
</style>
