<script setup lang="ts">
type PageHeroField = "lime" | "cinnabar" | "lavender" | "sand";

interface PageHeroAction {
  label: string;
  to?: string;
  href?: string;
  variant?: "solid" | "ghost";
  external?: boolean;
}

defineProps<{
  headingId?: string;
  tag: string;
  title: string;
  lines: string[];
  lead: string;
  sticker: string;
  field?: PageHeroField;
  actions?: PageHeroAction[];
}>();

const heroRef = useTemplateRef<HTMLElement>("heroRef");
const { bindPressFeedback, runWhenMotionAllowed } = useGsapMotion();
let cleanupTimeline: (() => void) | undefined;
let cleanupButtons: (() => void) | undefined;

onMounted(async () => {
  cleanupTimeline = await runWhenMotionAllowed(heroRef, ({ gsap }) => {
    const timeline = gsap.timeline({ defaults: { ease: "power3.out" } });

    timeline
      .from(
        ".page-hero__ink",
        {
          yPercent: 105,
          duration: 0.62,
          stagger: 0.07,
          ease: "power3.out",
        },
        0,
      )
      .from(
        ".page-hero__intro > *",
        {
          y: 18,
          opacity: 0,
          duration: 0.45,
          stagger: 0.06,
          ease: "power3.out",
        },
        0.28,
      )
      .from(
        ".page-hero__tag",
        {
          y: 22,
          opacity: 0,
          duration: 0.42,
          ease: "power3.out",
        },
        0.34,
      );
  });

  cleanupButtons = await bindPressFeedback(
    Array.from(heroRef.value?.querySelectorAll(".page-hero__cta") ?? []),
  );
});

onBeforeUnmount(() => {
  cleanupTimeline?.();
  cleanupButtons?.();
});
</script>

<template>
  <section
    ref="heroRef"
    class="hero page-hero"
    :class="[
      `page-hero--${field ?? 'lime'}`,
      `page-hero--lines-${Math.min(lines.length, 4)}`,
    ]"
    :data-field="field ?? 'lime'"
    :aria-labelledby="headingId ?? 'page-title'"
  >
    <div class="page-hero__inner">
      <h1
        :id="headingId ?? 'page-title'"
        class="page-hero__title"
        :aria-label="title"
      >
        <span
          v-for="(line, index) in lines"
          :key="line"
          class="page-hero__line"
        >
          <span class="page-hero__ink"
            >{{ line
            }}<span
              v-if="index === lines.length - 1"
              class="page-hero__dot"
              aria-hidden="true"
              >.</span
            ></span
          >
        </span>
      </h1>

      <div class="page-hero__foot">
        <div class="page-hero__intro">
          <span class="sticker page-hero__sticker">{{ sticker }}</span>
          <p class="page-hero__lead">{{ lead }}</p>
          <div v-if="actions?.length" class="page-hero__actions">
            <template v-for="action in actions" :key="action.label">
              <NuxtLink
                v-if="action.to"
                class="page-hero__cta"
                :class="[
                  `page-hero__cta--${action.variant ?? 'ghost'}`,
                  { 'page-hero__cta--icon': action.external },
                ]"
                :to="action.to"
              >
                <span
                  v-if="action.external"
                  class="page-hero__cta-badge"
                  aria-hidden="true"
                >
                  <svg
                    viewBox="0 0 24 24"
                    width="15"
                    height="15"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2.6"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    aria-hidden="true"
                  >
                    <path d="M6 18 18 6M8 6h10v10" />
                  </svg>
                </span>
                <span>{{ action.label }}</span>
              </NuxtLink>
              <a
                v-else
                class="page-hero__cta"
                :class="[
                  `page-hero__cta--${action.variant ?? 'ghost'}`,
                  { 'page-hero__cta--icon': action.external },
                ]"
                :href="action.href"
                :target="action.external ? '_blank' : undefined"
                :rel="action.external ? 'noopener' : undefined"
              >
                <span
                  v-if="action.external"
                  class="page-hero__cta-badge"
                  aria-hidden="true"
                >
                  <svg
                    viewBox="0 0 24 24"
                    width="15"
                    height="15"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2.6"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    aria-hidden="true"
                  >
                    <path d="M6 18 18 6M8 6h10v10" />
                  </svg>
                </span>
                <span>{{ action.label }}</span>
              </a>
            </template>
          </div>
        </div>

        <p class="page-hero__tag">{{ tag }}</p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.page-hero {
  --focus-ring: var(--ink);
  --hero-accent: var(--red);
  position: relative;
  isolation: isolate;
  overflow: clip;
  color: var(--ink);
}

.page-hero--lime {
  background: var(--acid);
}

.page-hero--cinnabar {
  background: var(--red);
  --hero-accent: var(--acid);
}

.page-hero--lavender {
  background: var(--purple);
  --hero-accent: var(--acid);
}

.page-hero--sand {
  background: var(--paper-aged);
}

.page-hero ::selection {
  background: var(--ink);
  color: var(--paper);
}

.page-hero__inner {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: clamp(28px, 4vh, 56px);
  /* Mirrors SiteHeader's horizontal-logo height until the mobile breakpoint. */
  min-height: calc(100svh - clamp(81.83px, 6.955vw, 100.02px) - 33px);
  padding: clamp(22px, 3.2vh, 34px) clamp(18px, 3.4vw, 48px)
    clamp(26px, 4vh, 40px);
}

.page-hero__title {
  margin: 0;
  color: var(--ink);
  font-family: var(--font-display);
  font-stretch: 75%;
  font-variation-settings: "wdth" 75;
  font-weight: var(--weight-heavy);
  line-height: 0.82;
  letter-spacing: -0.02em;
  text-transform: uppercase;
  font-optical-sizing: auto;
}

.page-hero--lines-2 .page-hero__title {
  font-size: clamp(3.5rem, min(14.5vw, 23svh), 14rem);
}

.page-hero--lines-3 .page-hero__title {
  font-size: clamp(3.25rem, min(12.4vw, 18.2svh), 12rem);
}

.page-hero--lines-4 .page-hero__title {
  font-size: clamp(2.9rem, min(14vw, 13.2svh), 9.5rem);
}

.page-hero__line {
  display: block;
  margin: -0.035em 0 -0.02em;
  padding: 0.035em 0.06em 0.02em 0;
  overflow: hidden;
}

.page-hero__ink {
  display: inline-block;
  will-change: transform;
}

.page-hero__dot {
  color: var(--hero-accent);
}

.page-hero__foot {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  align-items: end;
  gap: clamp(24px, 5vw, 72px);
}

.page-hero__intro {
  max-width: 620px;
}

.page-hero__sticker {
  margin-bottom: 16px;
}

.page-hero__lead {
  max-width: 46ch;
  margin: 0;
  color: var(--ink);
  font-family: var(--font-body);
  font-size: var(--type-lead);
  font-weight: var(--weight-medium);
  line-height: 1.45;
  text-wrap: pretty;
}

.page-hero__actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 12px;
  margin-top: 24px;
}

.page-hero__cta {
  display: inline-flex;
  min-height: 52px;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 0 20px;
  border: 2px solid var(--ink);
  border-radius: 3px;
  color: var(--ink);
  cursor: pointer;
  font-family: var(--font-ui);
  font-size: var(--type-ui);
  font-weight: var(--weight-bold);
  line-height: 1.2;
  letter-spacing: 0.01em;
  text-decoration: none;
  transition:
    transform 0.16s ease,
    box-shadow 0.16s ease,
    background-color 0.16s ease,
    color 0.16s ease;
}

.page-hero__cta--solid {
  background: var(--ink);
  color: var(--paper);
  box-shadow: 5px 5px 0 var(--hero-accent);
}

.page-hero__cta--solid.page-hero__cta--icon {
  padding: 0 20px 0 8px;
}

.page-hero__cta--solid:hover {
  transform: translate(-2px, -2px) rotate(-0.5deg);
  box-shadow: 8px 8px 0 var(--hero-accent);
}

.page-hero__cta--solid:active {
  transform: translate(1px, 1px);
  box-shadow: 4px 4px 0 var(--hero-accent);
}

.page-hero__cta-badge {
  display: grid;
  width: 32px;
  height: 32px;
  place-items: center;
  border-radius: 50%;
  background: var(--acid);
  color: var(--ink);
}

.page-hero__cta--ghost {
  background: transparent;
  color: var(--ink);
}

.page-hero__cta--ghost:hover {
  background: var(--paper);
  box-shadow: 5px 5px 0 var(--ink);
  transform: translate(-2px, -2px);
}

.page-hero__cta--ghost:active {
  background: var(--paper);
  box-shadow: 3px 3px 0 var(--ink);
  transform: translate(1px, 1px);
}

.page-hero__tag {
  display: inline-block;
  justify-self: end;
  max-width: 260px;
  margin: 0;
  padding: 12px 16px;
  border: 2px solid var(--ink);
  background: var(--paper);
  color: var(--ink);
  box-shadow: 7px 7px 0 var(--hero-accent);
  font-family: var(--font-ui);
  font-size: clamp(1rem, 1.4vw, 1.35rem);
  font-weight: var(--weight-heavy);
  line-height: 1.08;
  letter-spacing: 0.01em;
  text-align: left;
  text-transform: uppercase;
  text-wrap: balance;
  transform: rotate(1.5deg);
}

@media (max-width: 860px) {
  .page-hero__inner {
    min-height: calc(100svh - 85px);
    gap: 24px;
    padding: 18px 18px 24px;
  }

  .page-hero--lines-2 .page-hero__title {
    font-size: clamp(3.4rem, 21vw, 12rem);
    letter-spacing: -0.015em;
  }

  .page-hero--lines-3 .page-hero__title {
    font-size: clamp(3.1rem, 17.2vw, 10rem);
    letter-spacing: -0.015em;
  }

  .page-hero--lines-4 .page-hero__title {
    font-size: clamp(2.8rem, 14.6vw, 8rem);
    letter-spacing: -0.015em;
  }

  .page-hero__foot {
    grid-template-columns: 1fr;
    align-items: stretch;
    gap: 20px;
  }

  .page-hero__intro {
    max-width: none;
  }

  .page-hero__sticker {
    margin-bottom: 12px;
  }

  .page-hero__lead {
    max-width: 42ch;
    line-height: 1.4;
  }

  .page-hero__actions {
    flex-direction: column;
    align-items: stretch;
    gap: 10px;
    margin-top: 18px;
  }

  .page-hero__cta {
    width: 100%;
  }

  .page-hero__cta--ghost:hover,
  .page-hero__cta--ghost:active {
    background: var(--paper);
    box-shadow: none;
    transform: none;
  }

  .page-hero__tag {
    order: -1;
    justify-self: start;
    max-width: min(100%, 240px);
    box-shadow: 5px 5px 0 var(--hero-accent);
  }
}
</style>
