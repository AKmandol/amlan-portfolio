<script setup>
  const experiences = [
    {
      company: "Dynamic Tech It.",
      role: "Software Engineer",
      duration: "Sep 2026 - Present",
      location: "Dhanmondi, Dhaka, Bangladesh",
      current: true,
      points: [
        "Building AI SaaS and commerce products across Laravel, React and Vue.",
        "Designing backend APIs, data models and deployment workflows.",
        "Working with product requirements from architecture through release.",
      ],
    },
    {
      company: "Netcoden Inc.",
      role: "Software Engineer",
      duration: "Aug 2023 - Jul 2026",
      location: "Mirpur, Dhaka, Bangladesh",
      points: [
        "Built CRM, partner and payment modules with Laravel, AdonisJS and Vue.",
        "Implemented card and crypto payment flows, APIs and webhooks.",
        "Owned releases, troubleshooting and Linux operations with the team.",
      ],
    },
    {
      company: "Tech Solution IT Ltd.",
      role: "Full-Stack Developer",
      duration: "May 2022 - Jun 2023",
      location: "Dhaka, Bangladesh",
      points: [
        "Delivered Laravel and Vue applications from requirements to release.",
        "Improved database queries and integrated payments, analytics and CRM tools.",
        "Worked directly with clients to clarify scope and product decisions.",
      ],
    },
  ];
</script>

<template>
  <div class="experience">
    <section id="experience" class="section experience-section" aria-labelledby="experience-title">
      <div class="section-heading experience-heading">
        <div><p class="eyebrow">Experience</p><h2 id="experience-title">Where I’ve worked</h2></div>
        <p>I’ve built client applications, CRM and payment systems, and AI SaaS products with teams in Dhaka.</p>
      </div>

      <div class="experience-list">
        <article
          v-for="exp in experiences"
          :key="exp.company"
          class="experience-item"
          :class="{ 'experience-current': exp.current }"
        >
          <div class="experience-period">
            <span class="experience-date">{{ exp.duration }}</span>
            <small>{{ exp.location }}</small>
          </div>

          <div class="experience-role">
            <h3>{{ exp.role }}</h3>
            <p class="experience-company">{{ exp.company }}</p>
          </div>

          <ul>
            <li v-for="point in exp.points" :key="point">{{ point }}</li>
          </ul>
        </article>
      </div>
    </section>
  </div>
</template>

<style scoped>
.experience-list {
  display: grid;
  gap: 14px;
  border: 0;
}

.experience-list .experience-item {
  grid-template-columns: minmax(0, .65fr) minmax(0, .8fr) minmax(0, 1.55fr);
  gap: clamp(20px, 3vw, 42px);
  padding: clamp(20px, 3vw, 40px);
  border: 1px solid var(--line);
  border-radius: 16px;
  background: var(--paper);
}

.experience-list .experience-current {
  border-color: var(--accent);
}

.experience-date { font-size: 12px; }
.experience-current .experience-date { color: var(--accent); }
.experience-period small { display: block; color: var(--muted); font-size: 10px; }
.experience-role h3 { margin: 0 0 8px; font-size: clamp(23px, 2.4vw, 34px); line-height: 1.1; }
.experience-role .experience-company { color: var(--accent); font-size: 14px; }

@media (max-width: 980px) {
  .experience-list .experience-item { grid-template-columns: minmax(0, .8fr) minmax(0, 1.2fr); }
}

@media (max-width: 680px) {
  .experience-list .experience-item { grid-template-columns: minmax(0, 1fr); }
  .experience-item ul { grid-column: 1; }
}
</style>
