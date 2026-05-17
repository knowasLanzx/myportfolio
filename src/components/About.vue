<template>
  <div class="about">
    <div class="section-header">
      <h2>About Me</h2>
      <p class="section-subtitle">Get to know me better</p>
    </div>
    
    <div class="about-content">
      <div class="about-text">
        <p>
          I'm a passionate Full-Stack Developer with 5+ years of experience building web applications. 
          I specialize in creating clean, efficient code and delivering intuitive user experiences.
        </p>
        <p>
          My journey in tech started with a curiosity about how things work online. Since then, 
          I've worked with various technologies and learned that great software comes from understanding 
          both user needs and technical excellence.
        </p>
        <p>
          When I'm not coding, you can find me exploring new technologies, contributing to open-source projects, 
          or sharing knowledge with the developer community. I believe in continuous learning and staying 
          updated with industry trends.
        </p>
      </div>
      
      <div class="about-stats">
        <div class="stat">
          <div class="stat-number">50+</div>
          <div class="stat-label">Projects Completed</div>
        </div>
        <div class="stat">
          <div class="stat-number">30+</div>
          <div class="stat-label">Happy Clients</div>
        </div>
        <div class="stat">
          <div class="stat-number">1000+</div>
          <div class="stat-label">Hours Coded</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup></script>

<style scoped>
.about {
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

.about-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: start;
}

.about-text {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.about-text p {
  font-size: 1.05rem;
  line-height: 1.8;
  color: #555;
  margin: 0;
}

.about-stats {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.stat {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 1.5rem;
  background-color: #f9f9f9;
  border-radius: 8px;
  text-align: center;
}

.stat-number {
  font-size: 2.5rem;
  font-weight: 700;
  color: #000;
  margin-bottom: 0.5rem;
}

.stat-label {
  font-size: 1rem;
  color: #888;
}

@media (max-width: 768px) {
  .section-header h2 {
    font-size: 2rem;
  }

  .about-content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .about-stats {
    flex-direction: row;
    gap: 1rem;
  }

  .stat {
    flex: 1;
    padding: 1rem;
  }

  .stat-number {
    font-size: 2rem;
  }

  .stat-label {
    font-size: 0.85rem;
  }
}
</style>
