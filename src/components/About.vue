<script setup>
  const proofStats = [
    {
      value: "3+",
      label: "Years experience",
    },
    {
      value: "15+",
      label: "Systems delivered",
    },
    {
      value: "8+",
      label: "API integrations",
    },
  ];

  const capabilities = [
    {
      index: "01",
      title: "Make the problem clear",
      description: "I turn conversations, edge cases and business rules into a system the whole team can reason about.",
    },
    {
      index: "02",
      title: "Build the useful version",
      description: "I focus on the workflows people repeat every day, then make those paths fast, forgiving and easy to maintain.",
    },
    {
      index: "03",
      title: "Handle the difficult edges",
      description: "Payments, webhooks, permissions and integrations are designed with failure states and traceability in mind.",
    },
    {
      index: "04",
      title: "Stay after launch",
      description: "I ship, monitor and improve the product instead of treating deployment as the finish line.",
    },
  ];
</script>

<template>
  <section id="about" class="section about-section" aria-labelledby="about-title">
    <div class="about-content">
      <p class="eyebrow">How I work</p>
      <h2 id="about-title" class="lead">Start with the workflow.<br /> <em>Follow it into production.</em></h2>
      <p class="about-note">I work directly with product owners and users to understand what they do every day and where the software needs to make their job easier.</p>
    </div>

    <div class="proof-grid" aria-label="Professional proof points">
      <article v-for="item in proofStats" :key="item.label">
        <strong>{{ item.value }}</strong>
        <span>{{ item.label }}</span>
      </article>
    </div>

    <div class="capability-list">
      <article v-for="capability in capabilities" :key="capability.title" class="capability-row">
        <span class="capability-index">{{ capability.index }}</span>
        <div>
          <h3>{{ capability.title }}</h3>
          <p>{{ capability.description }}</p>
        </div>
      </article>
    </div>
  </section>
</template>
