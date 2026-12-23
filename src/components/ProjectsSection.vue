<script setup>
const projects = [
  {
    title: "ModernTech HR Dashboard",
    tech: "HTML · CSS · JavaScript",
    image: "/images/ModernTech Employee Data Dashboard.png",
    alt: "ModernTech HR Dashboard",
    description:
     "A collaborative HR management dashboard built by a team of four. I developed the Employee Data Management feature, implementing CRUD operations, Local Storage persistence, employee search and filtering, modal forms, and responsive layouts.",
    github: "https://github.com/nonhlanhlakunene/moderntech-hr-dashboard",
    live: "https://nonhlanhlakunene.github.io/moderntech-hr-dashboard/",
  },
  {
    title: "The Flow Gallery",
    tech: "HTML · CSS · Grid",
    image: "/images/image.png",
    alt: "The Flow Gallery website",
    description:
      "An elegant, interactive media portfolio gallery styled with structural CSS filters, responsive card modules, and smooth visual hover layers.",
    github: "https://github.com/nonhlanhlakunene/the-flow-gallery",
    live: "https://nonhlanhlakunene.github.io/the-flow-gallery/",
  },
  {
    title: "WordPress",
    tech: "WordPress · Astra · Elementor · Formspree",
    image:
      "/images/Cream Portfolio Homepage with Maroon Accents.png",
    alt: "Personal WordPress portfolio website",
    description:
      "A personal developer portfolio built with WordPress, Astra and Elementor. Features a responsive one-page layout, section navigation, project showcases and a functional contact form integrated with Formspree. Deployed and hosted using Wasmer.",
    live: "https://myportfolio-nonhlanhla.wasmer.app/",
  },
];
</script>

<template>
  <section id="projects">
    <div class="container section-card">
      <h2>Projects</h2>
      <div class="accent-line"></div>
      <p>Here are some projects I've worked on during my training:</p>
      <div class="projects-grid">
        <div
          class="project-card"
          v-for="project in projects"
          :key="project.title"
        >
          <div class="project-screenshot">
            <img :src="project.image" :alt="project.alt" />
          </div>
          <div class="project-tech">{{ project.tech }}</div>
          <h3>{{ project.title }}</h3>
          <p>{{ project.description }}</p>
          <div class="project-links">
            <a
              v-if="project.live"
              :href="project.live"
              target="_blank"
              rel="noopener"
              class="btn-project"
              >View Project</a
            >
            <a
              v-if="project.github"
              :href="project.github"
              target="_blank"
              rel="noopener"
              class="btn-docs"
              >GitHub</a
            >
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
