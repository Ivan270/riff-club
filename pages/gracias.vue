<script setup lang="ts">
const heroActions = [
  { label: 'Volver al inicio', to: '/', variant: 'solid' as const },
  { label: 'Ver contacto', to: '/contacto', variant: 'ghost' as const }
]

useSeoMeta({
  title: 'Mensaje enviado | Riff Club',
  robots: 'noindex, nofollow'
})
</script>

<template>
  <PageHero
    heading-id="thank-you-title"
    title="Gracias por escribir"
    :lines="['Gracias', 'por', 'escribir']"
    tag="Riff Club"
    lead="Recibí tus datos. Te responderé para coordinar instrumento, nivel y horario."
    sticker="Mensaje recibido"
    field="lime"
    :actions="heroActions"
  />
</template>
