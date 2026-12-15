<template>
  <main class="contact-page">
    <section class="contact-section">
      <div class="container contact-panel">

        <div class="heading">
          <p class="eyebrow">GET IN TOUCH</p>

          <h1>Contact Us</h1>

          <p>
            Have questions about Pangasinan's destinations,
            culture, or heritage? Send us a message.
          </p>
        </div>

        <div class="contact-grid">

          <!-- Contact Information -->
          <div class="contact-info">
            <h2>Visit Pangasinan</h2>

            <p>
              We are here to help you discover the beauty,
              culture, and heritage of Pangasinan.
            </p>

            <div class="info-item">
              <span>📍</span>
              <div>
                <h3>Location</h3>
                <p>Pangasinan, Philippines</p>
              </div>
            </div>

            <div class="info-item">
              <span>📧</span>
              <div>
                <h3>Email</h3>
                <p>tourism@pangasinan.gov.ph</p>
              </div>
            </div>

            <div class="info-item">
              <span>📞</span>
              <div>
                <h3>Phone</h3>
                <p>09-456-823-452</p>
              </div>
            </div>
          </div>

          <!-- Contact Form -->
          <form class="contact-form" @submit.prevent="submitForm">

            <label for="name">
              Full Name
            </label>

            <input
              id="name"
              v-model="form.name"
              type="text"
              placeholder="Enter your name"
              required
            />

            <label for="email">
              Email Address
            </label>

            <input
              id="email"
              v-model="form.email"
              type="email"
              placeholder="Enter your email"
              required
            />

            <label for="message">
              Message
            </label>

            <textarea
              id="message"
              v-model="form.message"
              rows="6"
              placeholder="Write your message..."
              required
            ></textarea>

            <button type="submit">
              Send Message
            </button>

            <p v-if="sent" class="success">
              Thank you! Your message has been submitted.
            </p>

          </form>

        </div>

      </div>
    </section>
  </main>
</template>

<script setup>
import { reactive, ref } from 'vue'

useHead({
  title: 'Contact Us | Discover Pangasinan',
  meta: [
    {
      name: 'description',
      content:
        'Contact Discover Pangasinan for tourism, culture, heritage, and destination information.'
    }
  ]
})

const form = reactive({
  name: '',
  email: '',
  message: ''
})

const sent = ref(false)

function submitForm() {
  sent.value = true

  form.name = ''
  form.email = ''
  form.message = ''
}
</script>

<style scoped>
.contact-page {
  min-height: 100vh;
  background: transparent;
}

.contact-section {
  padding: 72px 0;
}

.container {
  width: min(1120px, calc(100% - 32px));
  margin: auto;
}

.contact-panel {
  max-width: 1040px;
  padding: clamp(24px, 4vw, 48px);
  border: 1px solid var(--glass-panel-border);
  border-radius: var(--glass-panel-radius);
  background: var(--glass-panel-fill);
  box-shadow: var(--glass-panel-shadow);
  backdrop-filter: blur(var(--glass-panel-blur));
  -webkit-backdrop-filter: blur(var(--glass-panel-blur));
}

.heading {
  max-width: 700px;
  margin-bottom: 36px;
}

.eyebrow {
  margin: 0 0 10px;

  color: var(--primary);

  font-size: 0.8rem;
  font-weight: 800;

  letter-spacing: 0.12em;
}

h1 {
  margin: 0 0 15px;

  color: var(--text);

  font-size: clamp(2.5rem, 7vw, 4rem);

  line-height: 1.1;
}

.heading > p:last-child {
  margin: 0;

  color: var(--muted);

  font-size: 1.05rem;
}

.contact-grid {
  display: grid;
  gap: 30px;
}

.contact-info,
.contact-form {
  padding: clamp(20px, 3vw, 30px);
  background: var(--glass-fill);
  border: 1px solid var(--glass-border);
  border-radius: 20px;
  box-shadow: var(--glass-shadow);
  backdrop-filter: blur(var(--glass-blur));
}

.contact-info h2 {
  margin: 0 0 12px;
  color: var(--text);
}

.contact-info > p {
  margin-bottom: 30px;

  color: var(--muted);
}

.info-item {
  display: flex;

  gap: 15px;

  margin-bottom: 22px;
}

.info-item > span {
  font-size: 1.5rem;
}

.info-item h3 {
  margin: 0 0 3px;

  color: var(--text);
}

.info-item p {
  margin: 0;

  color: var(--muted);
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.contact-form label {
  margin-top: 8px;

  color: var(--text);

  font-weight: 700;
}

.contact-form input,
.contact-form textarea {
  width: 100%;

  padding: 13px 15px;

  border: 1px solid rgba(37, 75, 62, 0.2);
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.64);
  color: var(--text);

  font: inherit;

  outline: none;
}

.contact-form textarea {
  resize: vertical;
}

.contact-form input:focus,
.contact-form textarea:focus {
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(27, 101, 78, 0.16);
}

.contact-form button {
  margin-top: 15px;

  padding: 14px 20px;

  border: 1px solid rgba(255, 255, 255, 0.42);
  border-radius: 10px;
  background: rgba(27, 101, 78, 0.9);
  color: white;

  font: inherit;

  font-weight: 700;

  cursor: pointer;

  transition: 0.2s ease;
}

.contact-form button:hover {
  background: rgba(18, 63, 52, 0.96);
  transform: translateY(-1px);
}

.success {
  margin: 10px 0 0;

  color: var(--primary);

  font-weight: 700;

  text-align: center;
}

@media (min-width: 700px) {
  .contact-grid {
    grid-template-columns: 1fr 1fr;
  }
}
</style>