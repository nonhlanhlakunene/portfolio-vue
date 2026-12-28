
<script setup>
const skillGroups = [
  {
    title: "Technologies I've Used",
    description: "Languages and frameworks I've worked with in projects.",
    icon: "code",
    skills: [
      { name: "HTML", icon: "devicon-html5-plain colored" },
      { name: "CSS", icon: "devicon-css3-plain colored" },
      { name: "JavaScript", icon: "devicon-javascript-plain colored" },
      { name: "Bootstrap", icon: "devicon-bootstrap-plain colored" },
      { name: "Vue.js", icon: "devicon-vuejs-plain colored" },
      { name: "WordPress", icon: "devicon-wordpress-plain" },
      { name: "Node.js", icon: "devicon-nodejs-plain colored" },
      { name: "Express.js", icon: "devicon-express-original" },
      { name: "PHP", icon: "devicon-php-plain colored" },
      { name: "MySQL", icon: "devicon-mysql-plain colored" }
    ]
  },
  {
    title: "Tools & Platforms",
    description: "Tools I use to build, manage and deploy projects.",
    icon: "tools",
    skills: [
      { name: "Git", icon: "devicon-git-plain colored" },
      { name: "GitHub", icon: "devicon-github-original" },
      { name: "Figma", icon: "devicon-figma-plain colored" },
      { name: "Postman", icon: "devicon-postman-plain colored" },
      { name: "Vercel", icon: "devicon-vercel-original" }
    ]
  },
  {
    title: "Other Technologies",
    description: "Technologies I've explored through coursework and practice.",
    icon: "explore",
    skills: [
      { name: "React", icon: "devicon-react-original colored" },
      { name: "Firebase", icon: "devicon-firebase-plain colored" },
      { name: "C#", icon: "devicon-csharp-plain colored" },
      { name: "Java", icon: "devicon-java-plain colored" }
    ]
  }
];
</script>

<template>
  <section id="skills">
    <div class="container section-card skills-section">

      <div class="skills-heading">
        <h2>Technologies & Tools</h2>
        <div class="accent-line"></div>
        <p>
          A look at the technologies I've used,
          the tools I work with and what I'm familiar with.
        </p>
      </div>

      <div class="skills-groups">
        <div
          class="skills-group"
          v-for="group in skillGroups"
          :key="group.title"
        >
          <div class="group-intro">
            

            <div class="group-text">
              <h3>{{ group.title }}</h3>
              <p>{{ group.description }}</p>
            </div>
          </div>

          <div class="group-skills">
            <div
              class="skill"
              v-for="skill in group.skills"
              :key="skill.name"
            >
              <i :class="skill.icon"></i>
              <span>{{ skill.name }}</span>
            </div>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>
