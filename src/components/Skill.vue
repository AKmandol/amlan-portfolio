<script setup>
const tools = [
  { name: "Laravel", logo: "/logo/laravel.svg" },
  { name: "Vue.js", logo: "/logo/vuedotjs.svg" },
  { name: "MySQL", logo: "/logo/mysql.svg" },
  { name: "cPanel", logo: "/logo/cpanel.svg" },
  { name: "Stripe", logo: "/logo/stripe.svg" },
  { name: "AdonisJS", logo: "/logo/adonisjs.svg" },
  { name: "Node.js", logo: "/logo/nodedotjs.svg" },
  { name: "Git", logo: "/logo/git.svg" },
  { name: "React.js", logo: "/logo/react.svg" },
  { name: "VPS Hosting", logo: "/logo/vps.svg" },
  { name: "Firebase", logo: "/logo/firebase.svg" },
  { name: "SSLCOMMERZ", logo: "/logo/sslcommerz.svg" },
];
</script>

<template>
  <section class="toolkit section" aria-labelledby="toolkit-title">
    <div class="toolkit-heading">
      <h2 id="toolkit-title">Working toolkit</h2>
    </div>

    <ul class="tech-grid">
      <li v-for="tool in tools" :key="tool.name">
        <img :src="tool.logo" alt="" width="28" height="28" loading="lazy" />
        <span>{{ tool.name }}</span>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.toolkit-heading {
  display: block;
  margin-bottom: clamp(22px, 4vw, 38px);
}

.tech-grid {
  position: relative;
  display: grid;
  grid-template-columns: repeat(6, minmax(0, 1fr));
  gap: 10px;
  margin: 0;
  padding: clamp(10px, 2vw, 24px);
  border-radius: 24px;
  background: radial-gradient(ellipse at 18% 0%, #8ce1b615, transparent 62%), var(--card-on-page);
  list-style: none;
}

.tech-grid li {
  position: relative;
  display: grid;
  justify-items: center;
  align-content: center;
  gap: 12px;
  min-height: 108px;
  padding: 14px 6px;
  border-radius: 16px;
  background: var(--paper);
  text-align: center;
  font-size: 13px;
  font-weight: 600;
}

.tech-grid img {
  width: 38px;
  height: 38px;
  padding: 7px;
  border-radius: 12px;
  object-fit: contain;
}

@media (prefers-reduced-motion: no-preference) {
  .tech-grid li { transition: transform 240ms ease, background-color 240ms ease; }
  .tech-grid li:hover { transform: translateY(-4px); background: var(--dark); }
}

@media (min-width: 781px) {
  .tech-grid li:nth-child(even) { margin-top: 10px; }
  .tech-grid li:nth-child(odd) { margin-bottom: 10px; }
}

@media (max-width: 780px) {
  .tech-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
}

@media (max-width: 420px) {
  .tech-grid li { min-height: 90px; font-size: 12px; }
}
</style>
