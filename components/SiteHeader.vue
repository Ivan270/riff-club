<script setup lang="ts">
type HeroField = "lime" | "cinnabar" | "lavender" | "sand";
const heroFields: HeroField[] = ["lime", "cinnabar", "lavender", "sand"];
const isHeroField = (value: string | undefined): value is HeroField =>
  heroFields.includes(value as HeroField);

const route = useRoute();
const { theme } = useTheme();
const isActive = (path: string) => route.path === path;

// Every page opens with a full-bleed hero; the header rides its colour field.
const heroFieldByPath: Record<string, HeroField> = {
  "/": "lime",
  "/clases-guitarra-electrica": "cinnabar",
  "/clases-guitarra-acustica": "lime",
  "/clases-bajo": "lavender",
  "/sobre-mi": "sand",
  "/contacto": "cinnabar",
  "/gracias": "lime",
};
const isRidingHero = ref(Boolean(heroFieldByPath[route.path]));
const rideField = ref<HeroField>(heroFieldByPath[route.path] ?? "lime");
const isOnHero = computed(() => isRidingHero.value);
const usesOnyxLogo = computed(() => isOnHero.value || theme.value === "light");

const navItems = [
  { label: "Eléctrica", to: "/clases-guitarra-electrica" },
  { label: "Acústica", to: "/clases-guitarra-acustica" },
  { label: "Bajo", to: "/clases-bajo" },
  { label: "Método", to: "/sobre-mi" },
  { label: "Contacto", to: "/contacto", cta: true },
];

let frame: number | undefined;

const updateHeroRide = () => {
  const hero = document.querySelector<HTMLElement>(".hero");

  if (!hero) {
    isRidingHero.value = false;
    return;
  }

  const field = hero.dataset.field;
  rideField.value = isHeroField(field) ? field : "lime";
  // Stay on the hero's field while any part of it is still behind the sticky header.
  isRidingHero.value = hero.getBoundingClientRect().bottom > 0;
};

const scheduleHeroRideUpdate = () => {
  if (frame !== undefined) {
    return;
  }

  frame = window.requestAnimationFrame(() => {
    frame = undefined;
    updateHeroRide();
  });
};

watch(
  () => route.path,
  async (path) => {
    const field = heroFieldByPath[path];
    rideField.value = field ?? "lime";
    isRidingHero.value = Boolean(field);
    await nextTick();
    updateHeroRide();
    scheduleHeroRideUpdate();
  },
);

onMounted(() => {
  updateHeroRide();
  window.addEventListener("scroll", scheduleHeroRideUpdate, { passive: true });
  window.addEventListener("resize", scheduleHeroRideUpdate, { passive: true });
});

onBeforeUnmount(() => {
  window.removeEventListener("scroll", scheduleHeroRideUpdate);
  window.removeEventListener("resize", scheduleHeroRideUpdate);

  if (frame !== undefined) {
    window.cancelAnimationFrame(frame);
    frame = undefined;
  }
});
</script>

<template>
  <header
    class="site-header"
    :class="[
      { 'site-header--on-hero': isOnHero },
      isOnHero ? `site-header--on-${rideField}` : null,
    ]"
  >
    <NuxtLink class="brand" to="/" aria-label="Ir al inicio — Riff Club">
      <span class="brand-mark brand-mark--horizontal" aria-hidden="true">
        <img
          class="brand-logo"
          :class="{ 'is-active': !usesOnyxLogo }"
          src="/logo-full-dark.svg"
          alt=""
        />
        <img
          class="brand-logo"
          :class="{ 'is-active': usesOnyxLogo }"
          src="/logo-full-light.svg"
          alt=""
        />
      </span>
      <span class="brand-mark brand-mark--symbol" aria-hidden="true">
        <img
          class="brand-symbol"
          :class="{ 'is-active': !usesOnyxLogo }"
          src="/isotype-dark.svg"
          alt=""
        />
        <img
          class="brand-symbol"
          :class="{ 'is-active': usesOnyxLogo }"
          src="/isotype-light.svg"
          alt=""
        />
      </span>
    </NuxtLink>
    <nav aria-label="Navegación principal">
      <NuxtLink
        v-if="route.path !== '/'"
        class="nav-link"
        :class="{ active: isActive('/') }"
        to="/"
        :aria-current="isActive('/') ? 'page' : undefined"
        >Inicio</NuxtLink
      >
      <NuxtLink
        v-for="item in navItems"
        :key="item.to"
        class="nav-link"
        :class="{ active: isActive(item.to), 'nav-cta': item.cta }"
        :to="item.to"
        :aria-current="isActive(item.to) ? 'page' : undefined"
        >{{ item.label }}</NuxtLink
      >
      <ThemeToggle />
    </nav>
    <MobileMenu :items="navItems" />
  </header>
</template>

<style scoped>
.site-header {
  position: sticky;
  top: 0;
  z-index: 20;
  display: flex;
  gap: 18px;
  align-items: center;
  justify-content: space-between;
  padding: 14px 18px 16px;
  background: var(--header-bg);
  border-bottom: 3px solid var(--section-border);
  backdrop-filter: blur(10px);
}

.site-header--on-hero {
  --focus-ring: var(--ink);
  background: var(--acid);
  border-bottom-color: transparent;
  backdrop-filter: none;
}

.site-header--on-lime {
  background: var(--acid);
}

.site-header--on-cinnabar {
  background: var(--red);
}

.site-header--on-lavender {
  background: var(--purple);
}

.site-header--on-sand {
  background: var(--paper-aged);
}

.brand {
  display: inline-flex;
  flex: 0 1 auto;
  align-items: center;
  min-width: 0;
  text-decoration: none;
}

.brand-mark {
  display: grid;
}

.brand-mark--symbol {
  display: none;
}

.brand-mark > * {
  grid-area: 1 / 1;
  opacity: 0;
}

.brand-mark > .is-active {
  opacity: 1;
}

.brand-logo {
  display: block;
  width: clamp(180px, 15.3vw, 220px);
  min-width: 180px;
  height: auto;
}

.brand-symbol {
  display: block;
  width: 52px;
  height: 52px;
}

nav {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  align-items: center;
  justify-content: flex-end;
  overflow: visible;
  font-family: var(--font-ui);
  font-size: var(--type-ui);
}

.nav-link {
  position: relative;
  display: inline-flex;
  min-height: 44px;
  align-items: center;
  justify-content: center;
  padding: 7px 9px;
  color: var(--page-text);
  white-space: nowrap;
  text-decoration: none;
  font-family: var(--font-ui);
  font-size: var(--type-ui);
  font-weight: var(--weight-medium);
  line-height: 1.2;
  letter-spacing: 0.01em;
}

.nav-link::after {
  content: "";
  position: absolute;
  left: 7px;
  right: 7px;
  bottom: 0;
  height: 4px;
  background: var(--acid);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.16s ease;
}

.nav-link:hover::after,
.nav-link.active::after {
  transform: scaleX(1);
}

.nav-link.active {
  color: var(--page-text);
}

.nav-cta {
  background: var(--red);
  color: var(--ink);
  border: 2px solid var(--paper);
}

.nav-cta:hover,
.nav-cta.active {
  background: var(--red);
  color: var(--ink);
}

.site-header--on-hero .nav-link,
.site-header--on-hero .nav-link.active {
  color: var(--ink);
}

.site-header--on-hero .nav-link::after {
  background: var(--ink);
}

.site-header--on-hero .nav-cta {
  border-color: var(--ink);
}

.site-header--on-cinnabar .nav-cta,
.site-header--on-cinnabar .nav-cta:hover,
.site-header--on-cinnabar .nav-cta.active {
  background: var(--ink);
  color: var(--paper);
}

.site-header--on-hero :deep(.theme-toggle) {
  border-color: var(--ink);
  box-shadow: 4px 4px 0 var(--ink);
}

.site-header--on-hero :deep(.theme-toggle[aria-pressed="true"]) {
  box-shadow: 4px 4px 0 var(--red);
}

.site-header--on-cinnabar :deep(.theme-toggle[aria-pressed="true"]) {
  box-shadow: 4px 4px 0 var(--ink);
}

.site-header--on-hero :deep(.mobile-menu-toggle) {
  border-color: var(--ink);
  box-shadow: 5px 5px 0 var(--ink);
}

@media (max-width: 900px) {
  .site-header {
    align-items: center;
  }

  .site-header > nav {
    display: none;
  }

  .brand-mark--horizontal {
    display: none;
  }

  .brand-mark--symbol {
    display: grid;
  }
}
</style>
