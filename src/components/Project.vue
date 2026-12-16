<script setup>
import { ref } from "vue";

const projects = [
  {
    number: "01", title: "Janbo AI", category: "AI SaaS platform",
    lead: "One prompt, multiple leading AI models, and a clearer way to compare what each model does best.",
    contribution: "Built product workflows, model integrations, the credit-based usage system and payment experience across the Laravel and React stack.",
    outcome: "Every request has a traceable cost, users can compare responses side by side, and the platform can combine them into a single answer.",
    role: "Full-stack engineering", tech: ["Laravel", "React", "AI APIs", "Payments"],
    link: "https://janboai.com/", images: ["/project/jan1.avif", "/project/jan2.jpeg", "/project/jan3.jpeg"], color: "cobalt",
  },
  {
    number: "02", title: "Forex CRM", category: "Operations & customer management",
    lead: "A working CRM for teams that need customer history, leads and daily operational data in one dependable system.",
    contribution: "Developed backend services, lead-management workflows and reporting dashboards while translating operational requirements into maintainable modules.",
    outcome: "Sales and support teams work from a shared customer record instead of disconnected manual processes.",
    role: "Backend & product engineering", tech: ["Laravel", "AdonisJS", "Vue", "MySQL"],
    link: "https://forexcrm.ca", images: ["/project/forex1.png", "/project/forex2.png", "/project/forex3.avif"], color: "coral",
  },
  {
    number: "03", title: "Tour Operations", category: "Travel & booking platform",
    lead: "A connected booking operation covering customer requests, payments and the internal work behind each trip.",
    contribution: "Designed backend APIs, payment integrations and the interface used to manage bookings and customer activity.",
    outcome: "A multi-step manual booking process became one trackable workflow with clear payment states.",
    role: "Full-stack engineering", tech: ["Laravel", "Vue", "SSLCommerz", "MySQL"],
    link: "https://tour.amlanbd.com", images: ["/project/tour1.avif", "/project/tour2.avif", "/project/tour3.avif"], color: "olive",
  },
  {
    number: "04",
    title: "E-Commerce Platform",
    category: "Retail & e-commerce",
    lead: "An online storefront where customers can browse products, place orders, and track their purchases.",
    contribution: "Implemented the product catalog, shopping cart, and checkout flow, and integrated payment options.",
    outcome: "Customers can go from browsing the catalog to paying for and tracking an order in one place.",
    role: "Backend Developer",
    tech: ["Laravel", "Vue", "Stripe", "MySQL"],
    link: "https://ecom.amlanbd.com",
    images: ["/project/ecom1.avif", "/project/ecom2.jpg", "/project/ecom3.avif"],
  },
];

const activeImages = ref(projects.map(() => 0));
const showImage = (projectIndex, imageIndex) => { activeImages.value[projectIndex] = imageIndex; };
</script>

<template>
  <section id="projects" class="section projects-section">
    <div class="section-heading project-heading">
      <div><p class="eyebrow">Selected work</p><h2>Products built around real operational problems.</h2></div>
      <p>From customer-facing storefronts to internal tools, these projects show how I build software for day-to-day business.</p>
    </div>

    <div class="project-list">
      <article v-for="(project, projectIndex) in projects" :key="project.title" class="project-case" :class="project.color && `project-${project.color}`">
        <div class="project-media">
          <div class="project-browser">
            <div class="browser-bar"><i></i><i></i><i></i><span>{{ project.category }}</span></div>
            <img :key="activeImages[projectIndex]" :src="project.images[activeImages[projectIndex]]" :alt="`${project.title} product screen ${activeImages[projectIndex] + 1}`" loading="lazy" decoding="async" />
          </div>
          <div class="project-thumbs" :aria-label="`${project.title} screenshots`">
            <button v-for="(image, imageIndex) in project.images" :key="image" type="button" :class="{ active: activeImages[projectIndex] === imageIndex }" :aria-pressed="activeImages[projectIndex] === imageIndex" :aria-label="`Show screenshot ${imageIndex + 1}`" @click="showImage(projectIndex, imageIndex)">{{ String(imageIndex + 1).padStart(2, "0") }}</button>
          </div>
        </div>

        <div class="project-story">
          <div class="project-title-row"><span>{{ project.number }}</span><p>{{ project.category }}</p></div>
          <h3>{{ project.title }}</h3>
          <p class="project-lead">{{ project.lead }}</p>
          <dl class="project-details">
            <div><dt>My contribution</dt><dd>{{ project.contribution }}</dd></div>
            <div><dt>What changed</dt><dd>{{ project.outcome }}</dd></div>
            <div><dt>Role</dt><dd>{{ project.role }}</dd></div>
          </dl>
          <div class="project-footer">
            <ul><li v-for="item in project.tech" :key="item">{{ item }}</li></ul>
            <a :href="project.link" target="_blank" rel="noopener noreferrer">Visit product <span>↗</span></a>
          </div>
        </div>
      </article>
    </div>
  </section>
</template>
