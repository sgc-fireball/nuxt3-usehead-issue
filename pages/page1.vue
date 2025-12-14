<template>
  <div>Page1 de-de</div>
</template>

<script setup>
useHead({
  htmlAttrs: {
    lang: 'de-de',
  },
  title: "Page1 de-de",
  link: [
    {
      hid: `canonical`,
      rel: 'canonical',
      href: 'http://localhost:3000/page1'
    },
    {
      hid: `alternate-en`,
      rel: "alternate",
      hreflang: 'en-gb',
      href: 'http://localhost:3000/page2'
    }
  ]
})
</script>
