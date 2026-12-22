<script setup lang="ts">
type Accent = 'red' | 'acid' | 'purple'
type HeroField = 'lime' | 'cinnabar' | 'lavender' | 'sand'

const props = defineProps<{
  eyebrow: string
  title: string
  titleLines: string[]
  lead: string
  sticker: string
  approachTitle: string
  body: string[]
  area: string
  related: Array<{ label: string; to: string }>
  accent: Accent
}>()

const whatsappHref =
  'https://wa.me/56995296324?text=Hola%2C%20quiero%20consultar%20por%20clases%20presenciales%20de%20guitarra%2Fbajo%20en%20La%20Reina.%20%C2%BFTienes%20horarios%20disponibles%3F'

const heroActions = [
  { label: 'Consultar por WhatsApp', href: whatsappHref, variant: 'solid' as const, external: true },
  { label: 'Ir al formulario', to: '/contacto#formulario', variant: 'ghost' as const },
]

const heroField = computed<HeroField>(() => {
  if (props.accent === 'red') return 'cinnabar'
  if (props.accent === 'purple') return 'lavender'
  return 'lime'
})

const servicePageRef = useTemplateRef<HTMLElement>('servicePageRef')
const { bindPressFeedback, runWhenMotionAllowed } = useGsapMotion()
let cleanupTimeline: (() => void) | undefined
let cleanupButtons: (() => void) | undefined

onMounted(async () => {
  cleanupTimeline = await runWhenMotionAllowed(servicePageRef, ({ gsap, ScrollTrigger }) => {
    const page = servicePageRef.value
    const animatedElements = page ? Array.from(page.querySelectorAll<HTMLElement>('.service-motion-target')) : []

    animatedElements.forEach((element) => {
      gsap.from(element, {
        y: 28,
        opacity: 0,
        duration: 0.48,
        ease: 'back.out(1.4)',
        scrollTrigger: {
          trigger: element,
          start: 'top 82%',
          once: true
        }
      })
    })

    ScrollTrigger.refresh()
  })

  cleanupButtons = await bindPressFeedback(Array.from(servicePageRef.value?.querySelectorAll('.related-links a') ?? []))
})

onBeforeUnmount(() => {
  cleanupTimeline?.()
  cleanupButtons?.()
})
</script>

<template>
  <div ref="servicePageRef" class="service-page" :class="`service-page--${accent}`">
    <PageHero
      heading-id="page-title"
      :title="title"
      :lines="titleLines"
      :tag="eyebrow"
      :lead="lead"
      sticker="Presenciales en La Reina"
      :field="heroField"
      :actions="heroActions"
    />

    <section class="section container content-grid" aria-labelledby="approach-title">
      <article class="panel main-panel flyer-panel service-motion-target">
        <span class="sticker">{{ sticker }}</span>
        <h2 id="approach-title">{{ approachTitle }}</h2>
        <p v-for="paragraph in body" :key="paragraph">{{ paragraph }}</p>
      </article>
      <aside class="panel area-panel venue-note service-motion-target" aria-labelledby="area-title">
        <h2 id="area-title">Zona de clases</h2>
        <p>{{ area }}</p>
      </aside>
    </section>

    <section class="section container related" aria-labelledby="related-title">
      <p class="eyebrow">También puedes revisar</p>
      <h2 id="related-title">Otros instrumentos</h2>
      <div class="related-links">
        <NuxtLink v-for="link in related" :key="link.to" class="service-motion-target" :to="link.to">{{ link.label }}</NuxtLink>
      </div>
    </section>

    <ContactCta />
  </div>
</template>

<style scoped>
.service-page {
  overflow: clip;
}

.content-grid {
  display: grid;
  grid-template-columns: minmax(0, 1.7fr) minmax(260px, .8fr);
  gap: 24px;
  align-items: stretch;
}

.panel {
  box-sizing: border-box;
  padding: 28px;
  border: 2px solid var(--section-border);
  background: var(--section-bg);
  color: var(--section-text);
}

.main-panel {
  box-shadow: 10px 10px 0 var(--service-accent);
}

.flyer-panel {
  position: relative;
  overflow: hidden;
  background: linear-gradient(180deg, var(--section-bg-start), var(--section-bg-end));
  border-style: dashed;
}

.flyer-panel::after {
  content: '';
  position: absolute;
  inset: auto -16px -18px -16px;
  height: 34px;
  background: repeating-linear-gradient(90deg, transparent 0 16px, var(--section-border) 16px 19px);
  opacity: .28;
}

.area-panel {
  background: var(--paper);
  color: var(--ink);
}

.venue-note {
  border-color: var(--ink);
  box-shadow: -8px 10px 0 var(--area-accent);
}

h2 {
  font-family: var(--font-heading);
  margin: 14px 0 18px;
  font-size: var(--type-h2);
  font-weight: var(--weight-heavy);
  line-height: var(--leading-heading);
  letter-spacing: var(--tracking-heading);
}

p {
  line-height: 1.65;
}

.panel p {
  color: var(--section-muted);
}

.area-panel p {
  color: var(--ink);
}

.related {
  padding-top: 36px;
}

.related-links {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
}

.related-links a {
  box-sizing: border-box;
  padding: 20px;
  background: var(--service-accent);
  color: var(--ink);
  border: 2px solid var(--ink);
  box-shadow: 6px 6px 0 var(--paper);
  font-family: var(--font-ui);
  font-weight: var(--weight-semibold);
  text-decoration: none;
  clip-path: polygon(0 8%, 96% 0, 100% 92%, 4% 100%);
}

.related-links a:nth-child(2) {
  background: var(--paper);
}

.service-page--red {
  --service-accent: var(--red);
  --area-accent: var(--acid);
}

.service-page--acid {
  --service-accent: var(--acid);
  --area-accent: var(--red);
}

.service-page--purple {
  --service-accent: var(--purple);
  --area-accent: var(--acid);
}

.service-page--purple .related-links a:first-child {
  color: var(--purple-link-text);
}

@media (max-width: 820px) {
  .content-grid,
  .related-links {
    grid-template-columns: 1fr;
  }

  .main-panel {
    box-shadow: 4px 6px 0 var(--service-accent);
  }

  .venue-note {
    box-shadow: -4px 6px 0 var(--area-accent);
  }

  .related-links a {
    box-shadow: 4px 5px 0 var(--paper);
  }
}
</style>
