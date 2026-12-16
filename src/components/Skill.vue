<script setup>
const skillGroups = [
    {
        title: "Laravel",
        logo: "/logo/laravel.svg",
        items: ["Backend", "REST APIs", "Auth", "Services"],
    },
    {
        title: "Vue.js",
        logo: "/logo/vuedotjs.svg",
        items: ["SPA", "Components", "Dashboards", "Vuex"],
    },
    {
        title: "MySQL",
        logo: "/logo/mysql.svg",
        items: ["Schema", "Queries", "Relations", "Tuning"],
    },
    {
        title: "cPanel",
        logo: "/logo/cpanel.svg",
        items: ["Hosting", "Domains", "Email", "Server Tools"],
    },
    {
        title: "Stripe",
        logo: "/logo/stripe.svg",
        items: ["Payments", "Checkout", "Webhooks", "States"],
    },
    {
        title: "AdonisJS",
        logo: "/logo/adonisjs.svg",
        items: ["Backend", "REST APIs", "Auth", "Services"],
    },
    {
        title: "Node.js",
        logo: "/logo/nodedotjs.svg",
        items: ["Backend", "REST APIs", "Auth", "Services"],
    },
    {
        title: "Git",
        logo: "/logo/git.svg",
        items: ["Version Control", "Branches", "Merges", "CI/CD"],
    },
    {
        title: "React.js",
        logo: "/logo/react.svg",
        items: ["Components", "Hooks", "Dashboards"],
    },
    {
        title: "VPS Hosting",
        logo: "/logo/vps.svg",
        items: ["Linux", "Nginx", "PM2", "Deployments"],
    },
    {
        title: "Firebase",
        logo: "/logo/firebase.svg",
        items: ["Authentication", "Firestore"],
    },
    {
        title: "SSLCOMMERZ",
        logo: "/logo/sslcommerz.svg",
        items: ["Payment Gateway", "Checkout", "Transaction Validation"],
    },
];
</script>

<template>
    <section class="toolkit section" aria-labelledby="toolkit-title">
      <p class="eyebrow">Working toolkit</p>
      <div class="toolkit-heading">
        <h2 id="toolkit-title">Tools chosen for the product, not for the trend.</h2>
        <p>I work comfortably across the stack, with a strong bias toward reliable backend systems and practical interfaces.</p>
      </div>
      <ul class="toolkit-list">
        <li v-for="group in skillGroups" :key="group.title">
          <span class="toolkit-icon" aria-hidden="true">
            <img :src="group.logo" alt="" width="22" height="22" />
          </span>
          <strong>{{ group.title }}</strong>
          <span>{{ group.items.join(" · ") }}</span>
        </li>
      </ul>
    </section>
</template>

<style scoped>
.toolkit-list .toolkit-icon {
  display: grid;
  grid-row: 1 / 3;
  place-items: center;
  width: 36px;
  height: 36px;
  border: 1px solid var(--line);
  border-radius: 9px;
  background: var(--paper);
}

.toolkit-icon img {
  grid-row: auto;
  width: 22px;
  height: 22px;
  filter: brightness(0) saturate(100%) invert(87%) sepia(20%) saturate(713%) hue-rotate(83deg) brightness(98%) contrast(89%);
}
</style>
