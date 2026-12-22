<script setup lang="ts">
const whatsappHref =
  "https://wa.me/56995296324?text=Hola%2C%20quiero%20consultar%20por%20clases%20presenciales%20de%20guitarra%2Fbajo%20en%20La%20Reina.%20%C2%BFTienes%20horarios%20disponibles%3F";

const heroRef = useTemplateRef<HTMLElement>("heroRef");
const { bindPressFeedback, runWhenMotionAllowed } = useGsapMotion();
let cleanupTimeline: (() => void) | undefined;
let cleanupButtons: (() => void) | undefined;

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
        ".hero-poster",
        {
          y: 26,
          opacity: 0,
          scale: 0.97,
          duration: 0.5,
          ease: "power3.out",
        },
        0.34,
      );
  });

  cleanupButtons = await bindPressFeedback(
    Array.from(heroRef.value?.querySelectorAll(".hero-cta") ?? []),
  );
});

onBeforeUnmount(() => {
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

        <figure class="hero-poster">
          <img
            class="hero-poster__image"
            src="/media/hero-guitar-neck-poster.jpg"
            alt="Afiche de Riff Club con un mástil de guitarra eléctrica en diagonal sobre un sol rojo, con el texto «Guitarra eléctrica. Clases presenciales en La Reina»."
            width="1920"
            height="1080"
            decoding="async"
            fetchpriority="high"
          />
        </figure>
      </div>
    </div>
  </section>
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
  grid-template-columns: minmax(0, 1fr) clamp(320px, 30vw, 500px);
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

.hero-poster {
  width: clamp(320px, 30vw, 500px);
  margin: 0;
  justify-self: end;
  overflow: hidden;
  border: 2px solid var(--ink);
  border-radius: 3px;
  background: var(--ink);
  box-shadow: 8px 8px 0 var(--red);
  rotate: -1.4deg;
}

.hero-poster__image {
  display: block;
  width: 100%;
  height: auto;
  aspect-ratio: 16 / 9;
  object-fit: cover;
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

  .hero-poster {
    width: min(100%, 460px);
    justify-self: start;
    rotate: -0.8deg;
  }
}
</style>
