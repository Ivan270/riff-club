<script setup lang="ts">
useSeoMeta({
  title: "Profesor de guitarra y bajo en La Reina",
  description:
    "Conoce el método de clases personalizadas para guitarra eléctrica, acústica y bajo en Santiago Oriente.",
});

useCanonicalUrl();
</script>

<template>
  <div>
    <section class="section container about">
      <h1 class="display">Profesor de guitarra y bajo en La Reina</h1>
      <p class="lead">
        Las clases combinan diagnóstico, objetivos claros y canciones reales
        para que cada estudiante entienda qué practicar y por qué.
      </p>
      <h2 class="sticker" id="method">Método cercano y directo</h2>
      <ol class="setlist-steps" aria-labelledby="method">
        <li>
          <h3>Diagnóstico</h3>
          <p>Revisamos nivel, intereses, técnica, ritmo y bloqueos actuales.</p>
        </li>
        <li>
          <h3>Ruta</h3>
          <p>Definimos ejercicios y canciones conectadas con tus metas.</p>
        </li>
        <li>
          <h3>Práctica guiada</h3>
          <p>
            Te llevas indicaciones simples para avanzar entre clases sin perder
            foco.
          </p>
        </li>
      </ol>
    </section>
    <ContactCta />
  </div>
</template>

<style scoped>
.about .display {
  max-inline-size: 18ch;
}
.about .lead {
  margin: 24px 0 clamp(40px, 6vw, 72px);
  color: var(--muted);
}
.about .sticker {
  margin: 0 0 16px;
}
.setlist-steps {
  counter-reset: step;
  margin: 0;
  padding: 0 clamp(16px, 4vw, 36px);
  background: var(--paper);
  color: var(--ink);
  border: 2px solid var(--ink);
  box-shadow: 8px 8px 0 var(--brand-onyx);
}
.setlist-steps li {
  counter-increment: step;
  display: grid;
  grid-template-columns: 2ch minmax(0, 2fr) minmax(0, 3fr);
  align-items: baseline;
  gap: 8px clamp(16px, 3vw, 36px);
  padding-block: 24px;
}
.setlist-steps li + li {
  border-top: 1px solid var(--ink);
}
.setlist-steps li::before {
  content: counter(step, decimal-leading-zero);
  color: var(--ink);
  font-family: var(--font-ui);
  font-size: var(--type-label);
  font-weight: var(--weight-bold);
  letter-spacing: var(--tracking-label);
}
.setlist-steps p {
  margin: 0;
  color: var(--muted-ink);
}
.setlist-steps h3 {
  margin: 0;
  font-family: var(--font-display);
}
@media (max-width: 640px) {
  .setlist-steps li {
    grid-template-columns: 2ch minmax(0, 1fr);
  }
  .setlist-steps p {
    grid-column: 2;
  }
}
</style>
