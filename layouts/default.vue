<template>
  <nav>
    <NuxtLink to="/">Startpage</NuxtLink>
    |
    <NuxtLink to="/page1">Page1 de-de</NuxtLink>
    |
    <NuxtLink to="/page2">Page2 en-gb</NuxtLink>
    |
    <NuxtLink to="/slug-1">Slug 1</NuxtLink>
    |
    <NuxtLink to="/slug-2">Slug 2</NuxtLink>
  </nav>
  <main>
    <slot/>
  </main>
</template>
