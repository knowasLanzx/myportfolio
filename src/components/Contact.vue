<template>
  <div class="contact">
    <div class="section-header">
      <h2>Get In Touch</h2>
      <p class="section-subtitle">Let's work together</p>
    </div>

    <div class="contact-content">
      <div class="contact-info">
        <h3>Contact Information</h3>
        <div class="info-item">
          <span class="info-label">Email</span>
          <a href="mailto:charles@example.com" class="info-value">charles@example.com</a>
        </div>
        <div class="info-item">
          <span class="info-label">Phone</span>
          <a href="tel:+1234567890" class="info-value">+1 (234) 567-890</a>
        </div>
        <div class="info-item">
          <span class="info-label">Location</span>
          <p class="info-value">City, Country</p>
        </div>
        <div class="social-contact">
          <h4>Follow Me</h4>
          <div class="social-icons">
            <a href="#" class="social-icon" title="GitHub">GitHub</a>
            <a href="#" class="social-icon" title="LinkedIn">LinkedIn</a>
            <a href="#" class="social-icon" title="Twitter">Twitter</a>
            <a href="#" class="social-icon" title="Email">Email</a>
          </div>
        </div>
      </div>

      <form @submit.prevent="handleSubmit" class="contact-form">
        <div class="form-group">
          <label for="name">Name</label>
          <input 
            v-model="form.name"
            type="text" 
            id="name" 
            placeholder="Your name" 
            required
          />
        </div>

        <div class="form-group">
          <label for="email">Email</label>
          <input 
            v-model="form.email"
            type="email" 
            id="email" 
            placeholder="your@email.com" 
            required
          />
        </div>

        <div class="form-group">
          <label for="subject">Subject</label>
          <input 
            v-model="form.subject"
            type="text" 
            id="subject" 
            placeholder="What is this about?" 
            required
          />
        </div>

        <div class="form-group">
          <label for="message">Message</label>
          <textarea 
            v-model="form.message"
            id="message" 
            placeholder="Your message..." 
            rows="5"
            required
          ></textarea>
        </div>

        <button type="submit" class="submit-btn">Send Message</button>
        <p v-if="submitMessage" :class="['submit-message', submitStatus]">
          {{ submitMessage }}
        </p>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  subject: '',
  message: ''
})

const submitMessage = ref('')
const submitStatus = ref('')

const handleSubmit = () => {
  // Simulate form submission
  submitMessage.value = 'Thanks for reaching out! I\'ll get back to you soon.'
  submitStatus.value = 'success'
  
  // Reset form
  form.value = {
    name: '',
    email: '',
    subject: '',
    message: ''
  }

  // Clear message after 5 seconds
  setTimeout(() => {
    submitMessage.value = ''
  }, 5000)
}
</script>

<style scoped>
.contact {
  display: flex;
  flex-direction: column;
}

.section-header {
  text-align: center;
  margin-bottom: 3rem;
}

.section-header h2 {
  font-size: 2.5rem;
  font-weight: 700;
  margin: 0 0 0.5rem 0;
}

.section-subtitle {
  font-size: 1.1rem;
  color: #888;
  margin: 0;
}

.contact-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
  align-items: start;
}

.contact-info {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.contact-info h3 {
  font-size: 1.3rem;
  font-weight: 700;
  margin: 0;
}

.info-item {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.info-label {
  font-weight: 600;
  color: #666;
  font-size: 0.9rem;
}

.info-value {
  color: #000;
  text-decoration: none;
  font-size: 1.05rem;
  transition: color 0.3s ease;
}

.info-value:hover {
  color: #666;
}

.social-contact h4 {
  font-size: 1.1rem;
  font-weight: 700;
  margin: 1rem 0 0.75rem 0;
}

.social-icons {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.social-icon {
  padding: 0.6rem 1rem;
  border: 1px solid #f0f0f0;
  border-radius: 4px;
  text-decoration: none;
  color: #000;
  font-size: 0.9rem;
  font-weight: 500;
  transition: all 0.3s ease;
}

.social-icon:hover {
  border-color: #000;
  background-color: #000;
  color: #fff;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-group label {
  font-weight: 600;
  font-size: 0.95rem;
}

.form-group input,
.form-group textarea {
  padding: 0.85rem 1rem;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  font-size: 1rem;
  font-family: inherit;
  transition: all 0.3s ease;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #000;
  box-shadow: 0 0 0 3px rgba(0, 0, 0, 0.1);
}

.submit-btn {
  padding: 0.85rem 2rem;
  background-color: #000;
  color: #fff;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-top: 0.5rem;
}

.submit-btn:hover {
  background-color: #333;
  transform: translateY(-2px);
}

.submit-btn:active {
  transform: translateY(0);
}

.submit-message {
  padding: 1rem;
  border-radius: 4px;
  text-align: center;
  font-weight: 500;
  margin-top: 0.5rem;
}

.submit-message.success {
  background-color: #e8f5e9;
  color: #2e7d32;
  border: 1px solid #c8e6c9;
}

.submit-message.error {
  background-color: #ffebee;
  color: #c62828;
  border: 1px solid #ffcdd2;
}

@media (max-width: 768px) {
  .section-header h2 {
    font-size: 2rem;
  }

  .contact-content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .social-icons {
    flex-direction: column;
  }

  .social-icon {
    width: 100%;
    text-align: center;
  }
}
</style>
