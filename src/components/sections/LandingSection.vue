<template>
  <section
    id="landing"
    class="min-h-screen flex items-center justify-center relative overflow-hidden gradient-bg pt-20"
  >
    <!-- Animated Background Elements -->
    <div class="absolute inset-0 overflow-hidden">
      <div
        class="absolute top-20 left-10 w-72 h-72 bg-primary-500/10 rounded-full blur-3xl animate-float"
      ></div>
      <div
        class="absolute bottom-20 right-10 w-96 h-96 bg-primary-600/10 rounded-full blur-3xl animate-float"
        style="animation-delay: 1s"
      ></div>
    </div>

    <div class="container-custom px-4 sm:px-6 lg:px-8 relative z-10">
      <div class="text-center max-w-4xl mx-auto">
        <!-- Main Heading -->
        <h1
          class="text-5xl sm:text-6xl md:text-7xl font-bold mb-6 animate-slide-up"
        >
          <span class="text-gradient">SimControl</span>
          <br />
          <span class="text-slate-900 dark:text-white"
            >Votre Cockpit Ultime</span
          >
        </h1>

        <!-- Tagline -->
        <p
          class="text-xl sm:text-2xl text-slate-600 dark:text-slate-300 mb-8 animate-slide-up"
          style="animation-delay: 0.2s"
        >
          Boîtiers de commande professionnels pour jeux de simulation
          <br class="hidden sm:block" />
          Précision • Performance • Passion
        </p>

        <!-- CTA Buttons -->
        <div
          class="flex flex-col sm:flex-row gap-4 justify-center items-center animate-slide-up"
          style="animation-delay: 0.4s"
        >
          <Button
            variant="primary"
            size="lg"
            @click="scrollToSection('pricing')"
          >
            Découvrir nos offres
          </Button>
          <Button
            variant="outline"
            size="lg"
            @click="scrollToSection('contact')"
          >
            Nous contacter
          </Button>
        </div>

        <!-- Features Preview -->
        <div
          class="grid grid-cols-1 sm:grid-cols-3 gap-6 mt-16 animate-fade-in"
          style="animation-delay: 0.6s"
        >
          <div class="flex flex-col items-center space-y-2">
            <div
              class="w-16 h-16 bg-primary-500/20 rounded-full flex items-center justify-center"
            >
              <svg
                class="w-8 h-8 text-primary-500"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M13 10V3L4 14h7v7l9-11h-7z"
                />
              </svg>
            </div>
            <h3 class="font-semibold text-slate-900 dark:text-white">
              Haute Précision
            </h3>
            <p class="text-sm text-slate-600 dark:text-slate-400">
              Contrôles ultra-précis
            </p>
          </div>

          <div class="flex flex-col items-center space-y-2">
            <div
              class="w-16 h-16 bg-primary-500/20 rounded-full flex items-center justify-center"
            >
              <svg
                class="w-8 h-8 text-primary-500"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4"
                />
              </svg>
            </div>
            <h3 class="font-semibold text-slate-900 dark:text-white">
              Personnalisable
            </h3>
            <p class="text-sm text-slate-600 dark:text-slate-400">
              Adaptez à vos besoins
            </p>
          </div>

          <div class="flex flex-col items-center space-y-2">
            <div
              class="w-16 h-16 bg-primary-500/20 rounded-full flex items-center justify-center"
            >
              <svg
                class="w-8 h-8 text-primary-500"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"
                />
              </svg>
            </div>
            <h3 class="font-semibold text-slate-900 dark:text-white">
              Qualité Premium
            </h3>
            <p class="text-sm text-slate-600 dark:text-slate-400">
              Matériaux durables
            </p>
          </div>
        </div>

        <!-- Scroll Indicator -->
        <div class="mt-16 animate-bounce">
          <button
            @click="scrollToSection('home')"
            class="text-slate-400 hover:text-primary-500 transition-colors duration-200"
          >
            <svg
              class="w-8 h-8 mx-auto"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M19 14l-7 7m0 0l-7-7m7 7V3"
              />
            </svg>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import Button from "@/components/ui/Button.vue";
import { useSmoothScroll } from "@/composables/useSmoothScroll";

const { scrollToSection } = useSmoothScroll();
</script>
