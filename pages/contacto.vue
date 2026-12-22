<script setup lang="ts">
const whatsappHref =
  'https://wa.me/56995296324?text=Hola%2C%20quiero%20consultar%20por%20clases%20presenciales%20de%20guitarra%2Fbajo%20en%20La%20Reina.%20%C2%BFTienes%20horarios%20disponibles%3F'

const heroActions = [
  { label: 'Consultar por WhatsApp', href: whatsappHref, variant: 'solid' as const, external: true },
  { label: 'Ir al formulario', href: '#formulario', variant: 'ghost' as const },
]

const faqs = [
  { q: '¿Las clases son presenciales?', a: 'Sí. Las clases son presenciales en La Reina, Santiago de Chile.' },
  { q: '¿Puedo tomar clases si vivo en Ñuñoa o Las Condes?', a: 'Sí. Muchos estudiantes pueden venir desde Ñuñoa, Las Condes, Peñalolén, Providencia y otros sectores de Santiago Oriente.' },
  { q: '¿Necesito saber tocar antes de empezar?', a: 'No. Puedes partir desde cero en guitarra eléctrica, guitarra acústica o bajo.' },
  { q: '¿También sirven para nivel intermedio?', a: 'Sí. Trabajamos técnica, ritmo, repertorio, sonido y una ruta de práctica según tu nivel.' }
]

useSeoMeta({ title: 'Contacto | Clases de guitarra en La Reina', description: 'Agenda clases presenciales de guitarra o bajo en La Reina. Escríbeme por WhatsApp o envía el formulario.' })

useCanonicalUrl()

useHead({
  script: [
    {
      type: 'application/ld+json',
      textContent: JSON.stringify({
        '@context': 'https://schema.org',
        '@type': 'FAQPage',
        mainEntity: faqs.map((faq) => ({
          '@type': 'Question',
          name: faq.q,
          acceptedAnswer: { '@type': 'Answer', text: faq.a }
        }))
      })
    }
  ]
})
</script>

<template>
  <div>
    <PageHero
      heading-id="page-title"
      title="Agenda tu clase"
      :lines="['Agenda', 'tu clase']"
      tag="Contacto"
      lead="Cuéntame tu instrumento, nivel y disponibilidad. Respondo para coordinar una clase presencial en La Reina."
      sticker="La Reina · Santiago"
      field="cinnabar"
      :actions="heroActions"
    />
    <section class="section container contact" aria-labelledby="form-title">
      <aside class="contact-note">
        <span class="sticker">Para agendar</span>
        <h2 id="form-title">Lo que necesito saber</h2>
        <ul class="contact-list">
          <li>
            <strong>Instrumento</strong>
            <span>Guitarra eléctrica, acústica o bajo.</span>
          </li>
          <li>
            <strong>Nivel</strong>
            <span>Desde cero o con base previa.</span>
          </li>
          <li>
            <strong>Disponibilidad</strong>
            <span>Días y horarios que te acomoden.</span>
          </li>
        </ul>
        <a class="button button-primary" :href="whatsappHref" target="_blank" rel="noopener">WhatsApp</a>
      </aside>
      <form
        id="formulario"
        class="contact-form-card"
        name="contacto"
        method="POST"
        action="/gracias"
        data-netlify="true"
        netlify-honeypot="bot-field"
      >
        <input type="hidden" name="form-name" value="contacto">
        <p hidden>
          <label>No completar este campo <input name="bot-field" tabindex="-1" autocomplete="off"></label>
        </p>
        <label>Nombre <input name="name" autocomplete="name" required></label>
        <label>Email <input name="email" type="email" autocomplete="email" required></label>
        <label>Instrumento <input name="instrument" required></label>
        <label>Mensaje <textarea name="message" rows="5" required></textarea></label>
        <button class="button button-secondary" type="submit">Enviar formulario</button>
      </form>
    </section>
    <section class="section container" aria-labelledby="faq-title">
      <p class="eyebrow">Preguntas frecuentes</p>
      <h2 id="faq-title">Antes de escribir</h2>
      <div class="faq-list">
        <details v-for="faq in faqs" :key="faq.q" class="faq-row">
          <summary>{{ faq.q }}</summary>
          <p>{{ faq.a }}</p>
        </details>
      </div>
    </section>
  </div>
</template>

<style scoped>
.contact {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(320px, 420px);
  gap: clamp(40px, 6vw, 72px);
  align-items: start;
}
.contact-note {
  box-sizing: border-box;
  padding: clamp(22px, 4vw, 32px);
  border: 2px solid var(--ink);
  background: var(--paper);
  color: var(--ink);
  box-shadow: var(--shadow-hard);
}
.contact-note .sticker {
  margin-bottom: 18px;
}
.contact-note h2 {
  margin: 0 0 18px;
  font-size: var(--type-h3);
}
.contact-list {
  display: grid;
  gap: 14px;
  margin: 0 0 24px;
  padding: 0;
  list-style: none;
}
.contact-list li {
  display: grid;
  gap: 2px;
  padding-top: 14px;
  border-top: 1px solid var(--ink);
}
.contact-list li:first-child {
  padding-top: 0;
  border-top: 0;
}
.contact-list strong {
  font-family: var(--font-ui);
  font-size: var(--type-label);
  font-weight: var(--weight-bold);
  letter-spacing: var(--tracking-label);
  text-transform: uppercase;
}
.contact-list span {
  color: var(--muted-ink);
}
details p {
  color: var(--section-muted);
}
form {
  display: grid;
  gap: 14px;
  padding: 22px;
  background: var(--paper);
  color: var(--ink);
  box-shadow: 8px 8px 0 var(--red);
}
.contact-form-card {
  position: relative;
  box-sizing: border-box;
  border: 2px solid var(--ink);
}
label {
  display: grid;
  gap: 6px;
  font-family: var(--font-body);
  font-weight: var(--weight-medium);
}
input,
textarea {
  box-sizing: border-box;
  width: 100%;
  padding: 12px;
  border: 2px solid var(--ink);
  background: var(--paper);
  color: var(--ink);
  font: inherit;
}
h2 {
  font-family: var(--font-heading);
  font-size: var(--type-h2);
  font-weight: var(--weight-heavy);
  line-height: var(--leading-heading);
  letter-spacing: var(--tracking-heading);
}
.faq-row {
  position: relative;
  box-sizing: border-box;
  margin-bottom: 14px;
  padding: 18px 20px;
  border: 2px solid var(--section-border);
  background: var(--section-bg);
  color: var(--section-text);
  box-shadow: 6px 6px 0 var(--brand-onyx);
}
summary {
  cursor: pointer;
  font-family: var(--font-body);
  font-weight: var(--weight-medium);
  font-size: var(--type-ui);
}
@media (max-width: 860px) {
  .contact {
    grid-template-columns: 1fr;
  }
  .contact-form-card {
    box-shadow: 4px 6px 0 var(--red);
  }
  .faq-row {
    box-shadow: 4px 5px 0 var(--brand-onyx);
  }
}
</style>
