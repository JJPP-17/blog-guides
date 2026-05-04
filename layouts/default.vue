<template>
  <div class="bg-secondary text-primary dark:bg-alt-dark dark:text-secondary">
    <a href="#main-content" class="skip-link">
      Skip to main content
    </a>
    <Header />
    <Nuxt id="main-content" class="main-content" />
    <Footer />
  </div>
</template>

<style scoped>
.skip-link {
  position: absolute;
  top: 0.5rem;
  left: 0.5rem;
  z-index: 50;
  padding: 0.5rem 0.75rem;
  background: #fff;
  color: #111827;
  transform: translateY(-200%);
}

.skip-link:focus {
  transform: translateY(0);
}
</style>
