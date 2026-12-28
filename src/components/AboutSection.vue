<script setup> 
const paragraphs = [
  "I'm Nonhlanhla, a software developer intern based in Cape Town, South Africa. I'm at LC Studio, building on what I learned in the Life Choices Academy programme and working on practical projects with other people.",
  "I'm interested in how things work, and how people use them. What I enjoy most is seeing an idea take shape in code: writing something, refreshing the browser and watching it appear, especially after I've worked out why it wasn't working.",
  "I've been working on both frontend and backend, and I'm learning how the pieces fit together in a real application. I enjoy the process of experimenting and turning what I've imagined into something I can actually see and use."
]
</script> 

<template> 
    <section id="about"> 
        <div class="container section-card about-wrapper"> 
            <div class="about-img"> 
                <img src="/images/self-image.png" alt="Nonhlanhla Kunene's image" /> 
            </div> 
            <div class="about-text"> 
                <h2>About Me</h2> 
                <div class="accent-line"></div> 
                <p v-for="(text, index) in paragraphs" :key="index">{{ text }}</p> 
            </div> 
        </div> 
    </section> 
</template>