<script setup>
  import { onMounted, onUnmounted, ref } from "vue";
  import SkillImage from "./components/Skill.vue";
  import Header from "./components/Header.vue";
  import Hero from "./components/Hero.vue"
  import Project from "./components/Project.vue"
  import About from "./components/About.vue"
  import Experience from "./components/Experience.vue"
  import Contact from "./components/Contact.vue"
  import Footer from "./components/Footer.vue"

  const main = ref(null);
  let observer;

  onMounted(() => {
    if (!window.IntersectionObserver || window.matchMedia("(prefers-reduced-motion: reduce)").matches) return;

    observer = new IntersectionObserver((entries) => {
      for (const entry of entries) {
        if (!entry.isIntersecting) continue;
        entry.target.classList.add("entered");
        observer.unobserve(entry.target);
      }
    }, { threshold: 0.12 });

    for (const section of main.value.querySelectorAll(".section-heading, .project-case, .about-content, .experience-item, .toolkit-heading, .contact-intro")) {
      observer.observe(section);
    }
  });

  onUnmounted(() => observer?.disconnect());
</script>

<template>
  <div class="site-shell">
    <div class="reading-progress" aria-hidden="true"></div>
    <Header />

    <main id="top" ref="main">
      <Hero />
      <div class="section-band">
        <Project />
      </div>
      <About />
      <Experience />
      <SkillImage />
      <div class="section-band">
        <Contact />
      </div>
    </main>

    <Footer />

  </div>
</template>
