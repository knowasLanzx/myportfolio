<template>
  <div class="skills">
    <div class="section-header">
      <h2>Skills & Expertise</h2>
      <p class="section-subtitle">Technologies I work with</p>
    </div>
    
    <div class="skills-grid">
      <div v-for="category in skillsCategories" :key="category.name" class="skill-category">
        <h3>{{ category.name }}</h3>
        <div class="skill-items">
          <span v-for="skill in category.items" :key="skill" class="skill-badge">
            {{ skill }}
          </span>
        </div>
      </div>
    </div>

    <div class="proficiency-section">
      <h3>Proficiency Levels</h3>
      <div class="proficiency-list">
        <div v-for="skill in proficiencySkills" :key="skill.name" class="proficiency-item">
          <div class="proficiency-header">
            <span class="skill-name">{{ skill.name }}</span>
            <span class="level">{{ skill.level }}%</span>
          </div>
          <div class="progress-bar">
            <div class="progress-fill" :style="{ width: skill.level + '%' }"></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const skillsCategories = ref([
  {
    name: 'Frontend',
    items: ['Vue.js', 'React', 'JavaScript', 'TypeScript', 'HTML5', 'CSS3', 'Tailwind CSS', 'Bootstrap']
  },
  {
    name: 'Backend',
    items: ['Node.js', 'Express', 'Python', 'MongoDB', 'PostgreSQL', 'Firebase', 'GraphQL', 'REST APIs']
  },
  {
    name: 'Tools & DevOps',
    items: ['Git', 'GitHub', 'Docker', 'Vite', 'Webpack', 'Jest', 'GitHub Actions', 'AWS']
  },
  {
    name: 'Soft Skills',
    items: ['Problem Solving', 'Communication', 'Team Leadership', 'Project Management', 'Mentoring']
  }
])

const proficiencySkills = ref([
  { name: 'JavaScript/Vue.js', level: 95 },
  { name: 'React', level: 85 },
  { name: 'Node.js/Backend', level: 90 },
  { name: 'Database Design', level: 85 },
  { name: 'DevOps/Docker', level: 75 }
])
</script>

<style scoped>
.skills {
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

.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  margin-bottom: 3rem;
}

.skill-category {
  padding: 2rem;
  background-color: #f9f9f9;
  border-radius: 8px;
}

.skill-category h3 {
  font-size: 1.2rem;
  font-weight: 700;
  margin: 0 0 1.5rem 0;
}

.skill-items {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
}

.skill-badge {
  display: inline-block;
  background-color: #fff;
  color: #333;
  padding: 0.6rem 1rem;
  border: 1px solid #e0e0e0;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 500;
  transition: all 0.3s ease;
}

.skill-badge:hover {
  border-color: #000;
  color: #000;
  transform: translateY(-2px);
}

.proficiency-section {
  margin-top: 3rem;
  padding-top: 3rem;
  border-top: 1px solid #f0f0f0;
}

.proficiency-section h3 {
  font-size: 1.5rem;
  font-weight: 700;
  margin: 0 0 2rem 0;
}

.proficiency-list {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.proficiency-item {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.proficiency-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.skill-name {
  font-weight: 600;
  font-size: 1rem;
}

.level {
  font-weight: 700;
  color: #666;
}

.progress-bar {
  width: 100%;
  height: 8px;
  background-color: #f0f0f0;
  border-radius: 4px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background-color: #000;
  transition: width 0.3s ease;
}

@media (max-width: 768px) {
  .section-header h2 {
    font-size: 2rem;
  }

  .skills-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .proficiency-list {
    gap: 1.5rem;
  }
}
</style>
