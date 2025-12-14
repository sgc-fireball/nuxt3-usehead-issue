<template>
  <div>Startpage en-gb</div>
</template>

<script setup>
useHead({
  htmlAttrs: {
    lang: 'en-gb',
  },
  title: "Startpage",
  link: [
    {
      hid: `canonical`,
      rel: 'canonical',
      href: 'http://localhost:3000/'
    },
    {
      hid: `alternate-de`,
      rel: "alternate",
      hreflang: 'de-de',
      href: 'http://localhost:3000/?lang=de-de'
    },
    {
      hid: `alternate-en`,
      rel: "alternate",
      hreflang: 'en-gb',
      href: 'http://localhost:3000/?lang=en-gb'
    }
  ]
})
</script>
