<template>
  <div class="hero">
    <div class="hero-content">
      <h1 class="hero-title">Charles Lawrence I. Tadeo</h1>
      <p class="hero-subtitle">Full-Stack Developer & Problem Solver</p>
      <p class="hero-description">
        I create beautiful, responsive web applications with modern technologies. 
        Passionate about clean code and user-centric design.
      </p>
      <div class="hero-cta">
        <a href="#projects" class="btn btn-primary">View My Work</a>
        <a href="#contact" class="btn btn-secondary">Get in Touch</a>
      </div>
      <div class="social-links">
        <a href="#" title="GitHub" class="social-link">GitHub</a>
        <a href="#" title="LinkedIn" class="social-link">LinkedIn</a>
        <a href="#" title="Twitter" class="social-link">Twitter</a>
      </div>
    </div>
  </div>
</template>

<script setup></script>

<style scoped>
.hero {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  text-align: center;
}

.hero-content {
  max-width: 700px;
}

.hero-title {
  font-size: 3.5rem;
  font-weight: 800;
  letter-spacing: -1px;
  margin: 0 0 1rem 0;
  line-height: 1.1;
}

.hero-subtitle {
  font-size: 1.5rem;
  color: #666;
  margin: 0 0 1.5rem 0;
  font-weight: 500;
}

.hero-description {
  font-size: 1.1rem;
  color: #888;
  margin: 0 0 2rem 0;
  line-height: 1.6;
}

.hero-cta {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-bottom: 3rem;
  flex-wrap: wrap;
}

.btn {
  padding: 0.85rem 2rem;
  border: 2px solid #000;
  text-decoration: none;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  border-radius: 4px;
}

.btn-primary {
  background-color: #000;
  color: #fff;
}

.btn-primary:hover {
  background-color: #333;
  border-color: #333;
  transform: translateY(-2px);
}

.btn-secondary {
  background-color: #fff;
  color: #000;
}

.btn-secondary:hover {
  background-color: #f5f5f5;
  transform: translateY(-2px);
}

.social-links {
  display: flex;
  gap: 2rem;
  justify-content: center;
  padding-top: 2rem;
  border-top: 1px solid #f0f0f0;
}

.social-link {
  color: #666;
  text-decoration: none;
  font-size: 0.95rem;
  transition: color 0.3s ease;
}

.social-link:hover {
  color: #000;
}

@media (max-width: 768px) {
  .hero {
    min-height: 80vh;
    padding: 2rem 0;
  }

  .hero-title {
    font-size: 2.5rem;
  }

  .hero-subtitle {
    font-size: 1.25rem;
  }

  .hero-description {
    font-size: 1rem;
  }

  .hero-cta {
    gap: 0.75rem;
  }

  .btn {
    padding: 0.75rem 1.5rem;
    font-size: 0.9rem;
  }
}
</style>
