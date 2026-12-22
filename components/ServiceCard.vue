<script setup lang="ts">
defineProps<{
  title: string;
  text: string;
  to: string;
  invitation: string;
  variant: "electric" | "acoustic" | "bass";
}>();

const stringCountByVariant = {
  electric: 6,
  acoustic: 6,
  bass: 4,
} as const;
</script>

<template>
  <article class="service-card" :class="`service-card--${variant}`">
    <h3>{{ title }}</h3>
    <div class="instrument-mark" :class="variant" aria-hidden="true">
      <span
        v-for="stringIndex in stringCountByVariant[variant]"
        :key="stringIndex"
      ></span>
    </div>
    <p class="invitation">{{ invitation }}</p>
    <p>{{ text }}</p>
    <NuxtLink :to="to" :aria-label="`Ver clases de ${title}`">
      Ver clases <span aria-hidden="true">↗</span>
    </NuxtLink>
  </article>
</template>

<style scoped>
.service-card {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: clamp(20px, 2.4vw, 32px);
  min-width: 0;
  background: var(--paper);
  color: var(--ink);
  border: 2px solid var(--ink);
  box-shadow: 8px 8px 0 var(--brand-onyx);
}
.service-card--electric {
  background: var(--ink);
  color: var(--acid);
  box-shadow: 8px 8px 0 var(--acid);
  border-color: var(--acid);
}
.service-card--bass {
  background: var(--purple);
  box-shadow: 8px 8px 0 var(--purple);
}
h3 {
  margin: 0;
  font: var(--weight-bold) var(--type-label) / 1.2 var(--font-ui);
  letter-spacing: var(--tracking-label);
  text-transform: uppercase;
}
.invitation {
  font-family: var(--font-display);
  font-size: var(--type-h3);
  font-weight: var(--weight-bold);
  line-height: 1.08;
  letter-spacing: -0.015em;
}
.service-card p { margin: 0; }
.service-card--electric .invitation {
  rotate: -2deg;
  transform-origin: left center;
}
a {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: auto;
  min-height: 44px;
  border-top: 2px solid currentColor;
  color: inherit;
  font-family: var(--font-ui);
  font-weight: var(--weight-semibold);
}
a::after {
  content: "";
  position: absolute;
  inset: 0;
}
.service-card:focus-within {
  outline: 3px solid var(--page-text);
  outline-offset: 4px;
}
.instrument-mark {
  position: relative;
  height: 112px;
  margin-inline: calc(-1 * clamp(20px, 2.4vw, 32px));
  overflow: hidden;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 7px;
}
.instrument-mark span {
  display: block;
  flex: 0 0 auto;
  width: 100%;
  height: 3px;
  background: currentColor;
}
.electric span {
  width: 120%;
  align-self: center;
  rotate: -12deg;
}
.instrument-mark.acoustic {
  isolation: isolate;
  background: var(--paper-aged);
  color: var(--muted-ink);
}
.acoustic::before {
  content: "";
  position: absolute;
  z-index: -1;
  left: 22%;
  align-self: center;
  width: 84px;
  aspect-ratio: 1;
  border-radius: 50%;
  background: var(--ink);
  outline: 2px solid var(--muted-ink);
  outline-offset: 4px;
}
.bass span {
  height: 6px;
}
.bass span:nth-child(even) {
  width: 72%;
  align-self: flex-end;
}
</style>
