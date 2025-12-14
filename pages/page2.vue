<template>
  <div>Page2 en-gb</div>
</template>

<script setup>
useHead({
  htmlAttrs: {
    lang: 'de-de',
  },
  title: "Page2 en-gb",
  link: [
    {
      hid: `canonical`,
      rel: 'canonical',
      href: 'http://localhost:3000/page2'
    },
    {
      hid: `alternate-de`,
      rel: "alternate",
      hreflang: 'de-de',
      href: 'http://localhost:3000/page1'
    }
  ]
})
</script>
