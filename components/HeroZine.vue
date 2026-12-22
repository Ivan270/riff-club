<script setup lang="ts">
const whatsappHref =
  "https://wa.me/56995296324?text=Hola%2C%20quiero%20consultar%20por%20clases%20presenciales%20de%20guitarra%2Fbajo%20en%20La%20Reina.%20%C2%BFTienes%20horarios%20disponibles%3F";

const heroRef = useTemplateRef<HTMLElement>("heroRef");
const promoDialogRef = useTemplateRef<HTMLDialogElement>("promoDialogRef");
const promoVideoRef = useTemplateRef<HTMLVideoElement>("promoVideoRef");
const { bindPressFeedback, runWhenMotionAllowed } = useGsapMotion();
let cleanupTimeline: (() => void) | undefined;
let cleanupButtons: (() => void) | undefined;
let previousBodyOverflow: string | null = null;

const lockPageScroll = () => {
  if (previousBodyOverflow !== null) {
    return;
  }

  previousBodyOverflow = document.body.style.overflow;
  document.body.style.overflow = "hidden";
};

const unlockPageScroll = () => {
  if (previousBodyOverflow === null) {
    return;
  }

  document.body.style.overflow = previousBodyOverflow;
  previousBodyOverflow = null;
};

const openPromo = () => {
  const dialog = promoDialogRef.value;

  if (!dialog) {
    return;
  }

  if (typeof dialog.showModal === "function") {
    if (!dialog.open) {
      dialog.showModal();
    }
  } else {
    dialog.setAttribute("open", "");
  }

  lockPageScroll();
  promoVideoRef.value?.play().catch(() => {});
};

const closePromo = () => {
  const dialog = promoDialogRef.value;

  if (!dialog) {
    return;
  }

  if (dialog.open) {
    dialog.close();
  } else {
    dialog.removeAttribute("open");
    unlockPageScroll();
  }
};

const handleDialogClose = () => {
  promoVideoRef.value?.pause();
  unlockPageScroll();
};

const handleDialogClick = (event: MouseEvent) => {
  if (event.target === promoDialogRef.value) {
    closePromo();
  }
};

onMounted(async () => {
  cleanupTimeline = await runWhenMotionAllowed(heroRef, ({ gsap }) => {
    const timeline = gsap.timeline({ defaults: { ease: "power3.out" } });

    timeline
      .from(
        ".hero-title__ink",
        {
          yPercent: 105,
          duration: 0.62,
          stagger: 0.07,
          ease: "power3.out",
        },
        0,
      )
      .from(
        ".hero-intro > *",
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
        ".hero-reel",
        {
          y: 26,
          opacity: 0,
          scale: 0.97,
          duration: 0.5,
          ease: "power3.out",
        },
        0.34,
      )
      .from(
        ".hero-reel__tile",
        {
          y: 16,
          opacity: 0,
          duration: 0.42,
          stagger: 0.05,
          ease: "power3.out",
        },
        0.4,
      );
  });

  cleanupButtons = await bindPressFeedback(
    Array.from(heroRef.value?.querySelectorAll(".hero-cta, .hero-reel__card") ?? []),
  );
});

onBeforeUnmount(() => {
  promoVideoRef.value?.pause();

  if (promoDialogRef.value?.open) {
    promoDialogRef.value.close();
  }

  unlockPageScroll();
  cleanupTimeline?.();
  cleanupButtons?.();
});
</script>

<template>
  <section ref="heroRef" class="hero" data-field="lime" aria-labelledby="home-title">
    <div class="hero__inner">
      <h1 id="home-title" class="hero-title" aria-label="Clases de guitarra y bajo">
        <span class="hero-title__line"><span class="hero-title__ink">Clases de</span></span>
        {{ " " }}
        <span class="hero-title__line"><span class="hero-title__ink">guitarra</span></span>
        {{ " " }}
        <span class="hero-title__line"
          ><span class="hero-title__ink"
            >y bajo<span class="hero-title__dot" aria-hidden="true">.</span></span
          ></span
        >
      </h1>

      <div class="hero__foot">
        <div class="hero-intro">
          <span class="sticker hero-sticker">Presenciales en La Reina</span>
          <p class="hero-lead">
            Aprende guitarra eléctrica, acústica o bajo con método, canciones
            reales y una ruta clara para dejar de practicar a ciegas.
          </p>
          <div class="hero-actions">
            <a
              class="hero-cta hero-cta--solid"
              :href="whatsappHref"
              target="_blank"
              rel="noopener"
            >
              <span class="hero-cta__badge" aria-hidden="true">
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
              <span>Consultar por WhatsApp</span>
            </a>
            <NuxtLink class="hero-cta hero-cta--ghost" to="/contacto#formulario"
              >Ir al formulario</NuxtLink
            >
          </div>
        </div>

        <figure class="hero-reel">
          <button
            class="hero-reel__card"
            type="button"
            aria-haspopup="dialog"
            aria-label="Ver el video promocional de Riff Club, 20 segundos"
            @click="openPromo"
          >
            <span class="hero-reel__tiles" aria-hidden="true">
              <img
                class="hero-reel__tile hero-reel__tile--hero"
                src="/media/promo-tile-hero.jpg"
                alt=""
                width="360"
                height="640"
              />
              <img
                class="hero-reel__tile hero-reel__tile--logo"
                src="/media/promo-tile-logo.jpg"
                alt=""
                width="360"
                height="640"
              />
              <img
                class="hero-reel__tile hero-reel__tile--strings"
                src="/media/promo-tile-strings.jpg"
                alt=""
                width="360"
                height="640"
              />
              <img
                class="hero-reel__tile hero-reel__tile--route"
                src="/media/promo-tile-route.jpg"
                alt=""
                width="360"
                height="640"
              />
            </span>
            <span class="hero-reel__panel" aria-hidden="true">
              <span class="hero-reel__label">Promo</span>
              <span class="hero-reel__title">En 20 segundos</span>
            </span>
            <span class="hero-reel__play" aria-hidden="true">
              <svg viewBox="0 0 24 24" width="15" height="15" fill="currentColor" aria-hidden="true">
                <path d="M8 5.5v13l11-6.5-11-6.5Z" />
              </svg>
            </span>
          </button>
          <figcaption class="hero-reel__caption">Video promocional · 20 s</figcaption>
        </figure>
      </div>
    </div>
  </section>

  <dialog
    ref="promoDialogRef"
    class="promo-dialog"
    aria-labelledby="promo-dialog-title"
    @close="handleDialogClose"
    @click="handleDialogClick"
  >
    <div class="promo-dialog__head">
      <h2 id="promo-dialog-title" class="promo-dialog__title">Promo Riff Club</h2>
      <button class="promo-dialog__close" type="button" aria-label="Cerrar video" @click="closePromo">
        <span>Cerrar</span>
        <svg
          viewBox="0 0 24 24"
          width="14"
          height="14"
          fill="none"
          stroke="currentColor"
          stroke-width="2.6"
          stroke-linecap="round"
          aria-hidden="true"
        >
          <path d="M6 6l12 12M18 6 6 18" />
        </svg>
      </button>
    </div>
    <video
      ref="promoVideoRef"
      class="promo-dialog__video"
      controls
      playsinline
      preload="metadata"
      poster="/media/riff-club-promo-poster.jpg"
    >
      <source src="/media/riff-club-promo.mp4" type="video/mp4" />
    </video>
  </dialog>
</template>

<style scoped>
.hero {
  --focus-ring: var(--ink);
  position: relative;
  isolation: isolate;
  overflow: clip;
  background: var(--acid);
  color: var(--ink);
}

.hero ::selection {
  background: var(--ink);
  color: var(--acid);
}

.hero__inner {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: clamp(28px, 4vh, 56px);
  /* Mirrors SiteHeader's horizontal-logo height until the mobile breakpoint. */
  min-height: calc(100svh - clamp(81.83px, 6.955vw, 100.02px) - 33px);
  padding: clamp(22px, 3.2vh, 34px) clamp(18px, 3.4vw, 48px) clamp(26px, 4vh, 40px);
}

.hero-title {
  margin: 0;
  color: var(--ink);
  font-family: var(--font-display);
  font-stretch: 75%;
  font-variation-settings: "wdth" 75;
  font-size: clamp(3.25rem, min(12.4vw, 18.2svh), 12rem);
  font-weight: var(--weight-heavy);
  line-height: 0.82;
  letter-spacing: -0.02em;
  text-transform: uppercase;
  font-optical-sizing: auto;
}

.hero-title__line {
  display: block;
  margin: -0.035em 0 -0.02em;
  padding: 0.035em 0.06em 0.02em 0;
  overflow: hidden;
}

.hero-title__ink {
  display: inline-block;
  will-change: transform;
}

.hero-title__dot {
  margin-left: 0.01em;
  color: var(--red);
}

.hero__foot {
  display: grid;
  grid-template-columns: minmax(0, 1fr) clamp(260px, 25vw, 360px);
  align-items: end;
  gap: clamp(24px, 5vw, 72px);
}

.hero-intro {
  max-width: 620px;
}

.hero-sticker {
  margin-bottom: 16px;
}

.hero-lead {
  max-width: 46ch;
  margin: 0;
  color: var(--ink);
  font-family: var(--font-body);
  font-size: var(--type-lead);
  font-weight: var(--weight-medium);
  line-height: 1.45;
  text-wrap: pretty;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 12px;
  margin-top: 24px;
}

.hero-cta {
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

.hero-cta--solid {
  padding: 0 20px 0 8px;
  background: var(--ink);
  color: var(--paper);
  box-shadow: 5px 5px 0 var(--red);
}

.hero-cta--solid:hover {
  transform: translate(-2px, -2px) rotate(-0.5deg);
  box-shadow: 8px 8px 0 var(--red);
}

.hero-cta--solid:active {
  transform: translate(1px, 1px);
  box-shadow: 4px 4px 0 var(--red);
}

.hero-cta__badge {
  display: grid;
  width: 32px;
  height: 32px;
  place-items: center;
  border-radius: 50%;
  background: var(--acid);
  color: var(--ink);
}

.hero-cta--ghost {
  background: transparent;
  color: var(--ink);
}

.hero-cta--ghost:hover {
  background: var(--paper);
  box-shadow: 5px 5px 0 var(--ink);
  transform: translate(-2px, -2px);
}

.hero-cta--ghost:active {
  background: var(--paper);
  box-shadow: 3px 3px 0 var(--ink);
  transform: translate(1px, 1px);
}

.hero-reel {
  width: clamp(260px, 25vw, 360px);
  margin: 0;
  justify-self: end;
}

.hero-reel__card {
  position: relative;
  display: block;
  width: 100%;
  aspect-ratio: 16 / 10;
  padding: 0;
  overflow: hidden;
  border: 2px solid var(--ink);
  border-radius: 3px;
  background: var(--ink);
  color: var(--paper);
  cursor: pointer;
  text-align: center;
  box-shadow: 8px 8px 0 var(--red);
  isolation: isolate;
  transition:
    transform 0.16s ease,
    box-shadow 0.16s ease;
}

.hero-reel__card:hover {
  transform: translate(-3px, -3px) rotate(-0.7deg);
  box-shadow: 12px 12px 0 var(--red);
}

.hero-reel__card:active {
  transform: translate(1px, 1px);
  box-shadow: 5px 5px 0 var(--red);
}

.hero-reel__tiles {
  position: absolute;
  inset: 0;
  z-index: 0;
}

.hero-reel__tile {
  position: absolute;
  display: block;
  height: auto;
  border: 1px solid color-mix(in srgb, var(--paper) 28%, transparent);
  box-shadow: 0 0 0 1px color-mix(in srgb, var(--brand-onyx) 60%, transparent);
}

.hero-reel__tile--hero {
  top: -22%;
  left: -6%;
  width: 33%;
  rotate: -7deg;
}

.hero-reel__tile--logo {
  top: -26%;
  right: -5%;
  width: 31%;
  rotate: 6deg;
}

.hero-reel__tile--strings {
  bottom: -28%;
  left: -5%;
  width: 33%;
  rotate: 5deg;
}

.hero-reel__tile--route {
  right: 2%;
  bottom: -27%;
  width: 32%;
  rotate: -6deg;
}

.hero-reel__panel {
  position: absolute;
  top: 50%;
  left: 50%;
  z-index: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  translate: -50% -50%;
  padding: 10px 14px 9px;
  background: color-mix(in srgb, var(--ink) 88%, transparent);
}

.hero-reel__label {
  color: var(--acid);
  font-family: var(--font-ui);
  font-size: 0.6875rem;
  font-weight: var(--weight-bold);
  line-height: 1;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

.hero-reel__title {
  color: var(--acid);
  font-family: var(--font-ui);
  font-stretch: 80%;
  font-variation-settings: "wdth" 80;
  font-size: clamp(1.45rem, 2vw, 1.95rem);
  font-weight: var(--weight-heavy);
  line-height: 0.9;
  letter-spacing: -0.01em;
  text-transform: uppercase;
  white-space: nowrap;
}

.hero-reel__play {
  position: absolute;
  right: 12px;
  bottom: 11px;
  z-index: 2;
  display: grid;
  width: 34px;
  height: 34px;
  place-items: center;
  border-radius: 50%;
  background: var(--paper);
  color: var(--ink);
  box-shadow: 2px 2px 0 var(--red);
}

.hero-reel__caption {
  margin-top: 12px;
  color: var(--ink);
  font-family: var(--font-body);
  font-size: 0.9375rem;
  font-weight: 500;
  line-height: 1.3;
  text-align: left;
}

.promo-dialog {
  --focus-ring: var(--acid);
  width: min(92vw, 420px);
  max-height: 92svh;
  padding: 0;
  overflow: hidden;
  border: 3px solid var(--paper);
  border-radius: 3px;
  background: var(--ink);
  color: var(--paper);
  box-shadow: 10px 10px 0 var(--red);
}

.promo-dialog::backdrop {
  background: color-mix(in srgb, var(--brand-onyx) 86%, transparent);
}

.promo-dialog__head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 12px 14px 12px 18px;
  border-bottom: 2px solid color-mix(in srgb, var(--paper) 26%, transparent);
}

.promo-dialog__title {
  margin: 0;
  color: var(--acid);
  font-family: var(--font-ui);
  font-size: 1rem;
  font-weight: var(--weight-bold);
  line-height: 1.2;
  letter-spacing: 0.02em;
  text-transform: uppercase;
}

.promo-dialog__close {
  display: inline-flex;
  min-height: 40px;
  align-items: center;
  gap: 6px;
  padding: 0 12px;
  border: 2px solid var(--paper);
  border-radius: 3px;
  background: var(--paper);
  color: var(--ink);
  cursor: pointer;
  font-family: var(--font-ui);
  font-size: 0.875rem;
  font-weight: var(--weight-bold);
  line-height: 1;
}

.promo-dialog__video {
  display: block;
  width: 100%;
  max-height: calc(92svh - 68px);
  aspect-ratio: 9 / 16;
  object-fit: contain;
  background: var(--ink);
}

@media (max-width: 860px) {
  .hero__inner {
    min-height: calc(100svh - 85px);
    gap: 24px;
    padding: 18px 18px 24px;
  }

  .hero-title {
    font-size: clamp(3.1rem, 17.2vw, 10rem);
    letter-spacing: -0.015em;
  }

  .hero__foot {
    grid-template-columns: 1fr;
    align-items: stretch;
    gap: 20px;
  }

  .hero-intro {
    max-width: none;
  }

  .hero-sticker {
    margin-bottom: 12px;
  }

  .hero-lead {
    max-width: 42ch;
    line-height: 1.4;
  }

  .hero-actions {
    flex-direction: column;
    align-items: stretch;
    gap: 10px;
    margin-top: 18px;
  }

  .hero-cta {
    width: 100%;
  }

  .hero-cta--ghost:hover,
  .hero-cta--ghost:active {
    background: var(--paper);
    box-shadow: none;
    transform: none;
  }

  .hero-reel {
    width: min(100%, clamp(280px, 82vw, 460px));
    justify-self: start;
  }

  .hero-reel__caption {
    margin-top: 10px;
  }

  .hero-reel__card:hover,
  .hero-reel__card:active {
    transform: none;
    box-shadow: 8px 8px 0 var(--red);
  }
}
</style>
