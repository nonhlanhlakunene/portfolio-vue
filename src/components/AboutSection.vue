<script setup> 
const paragraphs = [ "I'm Nonhlanhla, a full-stack developer in training based in Cape Town, South Africa. I'm currently at LC Studio, where I'm building on what I learned during the Life Choices Academy programme.",
" I'm interested in how things work, and how people use them.", "What I enjoy most about development is seeing an idea take shape through code. There's something satisfying about writing something, refreshing the browser and seeing it appear on the screen. Even more so when I've spent time figuring out why something wasn't working and finally get it right.Since completing the learning phase at Life Choices Academy, I've moved into LC Studio, where I'm continuing to learn through practical projects and working with others. I've been exploring both frontend and backend development, learning how the different pieces fit together and getting a better understanding of what goes into building an application.", "I'm still figuring out which areas of development interest me most, but I know I enjoy the process of learning, experimenting and turning what I've imagined into something I can actually see and use." ] 
</script> 

<template> 
    <section id="about"> 
        <div class="container section-card about-wrapper"> 
            <div class="about-img"> 
                <img src="/images/undraw_programming_j1zw.png" alt="Programming illustration" /> 
            </div> 
            <div class="about-text"> 
                <h2>About Me</h2> 
                <div class="accent-line"></div> 
                <p v-for="(text, index) in paragraphs" :key="index">{{ text }}</p> 
            </div> 
        </div> 
    </section> 
</template>