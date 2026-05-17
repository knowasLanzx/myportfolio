<script setup>
import { ref } from 'vue'
import Hero from './components/Hero.vue'
import About from './components/About.vue'
import Projects from './components/Projects.vue'
import Skills from './components/Skills.vue'
import Contact from './components/Contact.vue'

const activeNav = ref('home')
</script>

<template>
  <div class="portfolio">
    <!-- Navigation -->
    <nav class="navbar">
      <div class="nav-container">
        <div class="logo-text">CTadeo</div>
        <ul class="nav-links">
          <li><a href="#home" @click="activeNav = 'home'" :class="{ active: activeNav === 'home' }">Home</a></li>
          <li><a href="#about" @click="activeNav = 'about'" :class="{ active: activeNav === 'about' }">About</a></li>
          <li><a href="#projects" @click="activeNav = 'projects'" :class="{ active: activeNav === 'projects' }">Projects</a></li>
          <li><a href="#skills" @click="activeNav = 'skills'" :class="{ active: activeNav === 'skills' }">Skills</a></li>
          <li><a href="#contact" @click="activeNav = 'contact'" :class="{ active: activeNav === 'contact' }">Contact</a></li>
        </ul>
      </div>
    </nav>

    <!-- Main Content -->
    <main class="main-content">
      <section id="home"><Hero /></section>
      <section id="about"><About /></section>
      <section id="projects"><Projects /></section>
      <section id="skills"><Skills /></section>
      <section id="contact"><Contact /></section>
    </main>

    <!-- Footer -->
    <footer class="footer">
      <p>&copy; 2026 Charles Lawrence I. Tadeo. All rights reserved.</p>
    </footer>
  </div>
</template>

<style scoped>
.portfolio {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  background-color: #ffffff;
  color: #1a1a1a;
}

.navbar {
  position: sticky;
  top: 0;
  z-index: 100;
  background-color: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid #f0f0f0;
  padding: 1rem 0;
}

.nav-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo-text {
  font-size: 1.5rem;
  font-weight: 700;
  letter-spacing: -0.5px;
}

.nav-links {
  display: flex;
  list-style: none;
  gap: 2rem;
  margin: 0;
  padding: 0;
}

.nav-links a {
  text-decoration: none;
  color: #666;
  font-size: 0.95rem;
  transition: color 0.3s ease;
  border-bottom: 2px solid transparent;
  padding-bottom: 0.25rem;
}

.nav-links a:hover,
.nav-links a.active {
  color: #000;
  border-bottom-color: #000;
}

.main-content {
  flex: 1;
  max-width: 1200px;
  width: 100%;
  margin: 0 auto;
  padding: 0 2rem;
}

main section {
  padding: 4rem 0;
  border-bottom: 1px solid #f5f5f5;
}

main section:last-child {
  border-bottom: none;
}

.footer {
  background-color: #f9f9f9;
  text-align: center;
  padding: 2rem;
  color: #999;
  font-size: 0.9rem;
  margin-top: 2rem;
}

@media (max-width: 768px) {
  .nav-container {
    padding: 0 1rem;
  }

  .logo-text {
    font-size: 1.25rem;
  }

  .nav-links {
    gap: 1rem;
    font-size: 0.85rem;
  }

  .main-content {
    padding: 0 1rem;
  }

  main section {
    padding: 2rem 0;
  }
}
</style>
