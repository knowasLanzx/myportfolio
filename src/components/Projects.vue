<template>
  <div class="projects">
    <div class="section-header">
      <h2>Featured Projects</h2>
      <p class="section-subtitle">Showcasing my best work</p>
    </div>
    
    <div class="projects-grid">
      <div v-for="project in projectsList" :key="project.id" class="project-card">
        <div class="project-image">
          <div class="image-placeholder">{{ project.icon }}</div>
        </div>
        <h3>{{ project.title }}</h3>
        <p class="project-description">{{ project.description }}</p>
        <div class="project-tags">
          <span v-for="tech in project.technologies" :key="tech" class="tag">
            {{ tech }}
          </span>
        </div>
        <div class="project-links">
          <a href="#" class="link">View Project</a>
          <a href="#" class="link">GitHub</a>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const projectsList = ref([
  {
    id: 1,
    title: 'E-Commerce Platform',
    description: 'A full-featured e-commerce platform with product catalog, shopping cart, and secure payment integration.',
    technologies: ['Vue.js', 'Node.js', 'MongoDB', 'Stripe'],
    icon: '🛍️'
  },
  {
    id: 2,
    title: 'Task Management App',
    description: 'Collaborative task management application with real-time updates and team collaboration features.',
    technologies: ['React', 'Firebase', 'Tailwind CSS'],
    icon: '✓'
  },
  {
    id: 3,
    title: 'Analytics Dashboard',
    description: 'Real-time analytics dashboard with interactive charts and data visualization.',
    technologies: ['Vue.js', 'Chart.js', 'Express', 'PostgreSQL'],
    icon: '📊'
  },
  {
    id: 4,
    title: 'Social Media App',
    description: 'Social networking platform with messaging, notifications, and user profiles.',
    technologies: ['Next.js', 'Prisma', 'PostgreSQL', 'Socket.io'],
    icon: '💬'
  },
  {
    id: 5,
    title: 'Blog CMS',
    description: 'Headless CMS for managing blog content with markdown support and SEO optimization.',
    technologies: ['Vue.js', 'GraphQL', 'Node.js', 'MongoDB'],
    icon: '📝'
  },
  {
    id: 6,
    title: 'Weather App',
    description: 'Weather application with location-based forecasts and beautiful UI design.',
    technologies: ['Vue.js', 'API Integration', 'Chart.js'],
    icon: '🌤️'
  }
])
</script>

<style scoped>
.projects {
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

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 2rem;
}

.project-card {
  border: 1px solid #f0f0f0;
  border-radius: 8px;
  padding: 2rem;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
}

.project-card:hover {
  border-color: #000;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transform: translateY(-4px);
}

.project-image {
  margin-bottom: 1.5rem;
}

.image-placeholder {
  font-size: 3rem;
  text-align: center;
  padding: 2rem;
  background-color: #f9f9f9;
  border-radius: 4px;
}

.project-card h3 {
  font-size: 1.25rem;
  font-weight: 700;
  margin: 0 0 0.75rem 0;
}

.project-description {
  font-size: 0.95rem;
  color: #666;
  line-height: 1.6;
  margin: 0 0 1.5rem 0;
  flex-grow: 1;
}

.project-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}

.tag {
  display: inline-block;
  background-color: #f0f0f0;
  color: #666;
  padding: 0.4rem 0.8rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 500;
}

.project-links {
  display: flex;
  gap: 1rem;
}

.link {
  flex: 1;
  text-align: center;
  padding: 0.75rem 1rem;
  border: 1px solid #f0f0f0;
  border-radius: 4px;
  text-decoration: none;
  color: #000;
  font-weight: 600;
  font-size: 0.9rem;
  transition: all 0.3s ease;
}

.link:hover {
  background-color: #000;
  color: #fff;
  border-color: #000;
}

@media (max-width: 768px) {
  .section-header h2 {
    font-size: 2rem;
  }

  .projects-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
}
</style>
