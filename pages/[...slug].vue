<template>
  <div>Slug Page {{ route.fullPath }}</div>
</template>

<script setup>
const route = useRoute()

useHead({
  htmlAttrs: {
    lang: 'de-de',
  },
  title: "Slug "+route.fullPath,
  link: [
    {
      hid: `canonical`,
      rel: 'canonical',
      href: 'http://localhost:3000' + route.fullPath
    },
    {
      hid: `alternate-de`,
      rel: "alternate",
      hreflang: 'de-de',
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
