<template>
  <section id="home" class="section-padding bg-white dark:bg-slate-900">
    <div class="container-custom">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
        <!-- Content -->
        <div class="space-y-6">
          <h2
            class="text-4xl md:text-5xl font-bold text-slate-900 dark:text-white"
          >
            L'Excellence au Service de la
            <span class="text-gradient"> Simulation</span>
          </h2>

          <p class="text-lg text-slate-600 dark:text-slate-300 leading-relaxed">
            SimControl conçoit et fabrique des boîtiers de commande haut de
            gamme pour les passionnés de simulation. Que vous soyez pilote
            virtuel, conducteur de course ou commandant de vaisseau spatial, nos
            contrôleurs vous offrent la précision et la fiabilité dont vous avez
            besoin.
          </p>

          <div class="space-y-4">
            <div class="flex items-start space-x-4">
              <div
                class="flex-shrink-0 w-12 h-12 bg-primary-500/20 rounded-lg flex items-center justify-center"
              >
                <svg
                  class="w-6 h-6 text-primary-500"
                  fill="none"
                  viewBox="0 0 24 24"
                  stroke="currentColor"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M5 13l4 4L19 7"
                  />
                </svg>
              </div>
              <div>
                <h3 class="font-semibold text-slate-900 dark:text-white mb-1">
                  Conception Française
                </h3>
                <p class="text-slate-600 dark:text-slate-400">
                  Développé et assemblé en France avec passion
                </p>
              </div>
            </div>

            <div class="flex items-start space-x-4">
              <div
                class="flex-shrink-0 w-12 h-12 bg-primary-500/20 rounded-lg flex items-center justify-center"
              >
                <svg
                  class="w-6 h-6 text-primary-500"
                  fill="none"
                  viewBox="0 0 24 24"
                  stroke="currentColor"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M5 13l4 4L19 7"
                  />
                </svg>
              </div>
              <div>
                <h3 class="font-semibold text-slate-900 dark:text-white mb-1">
                  Compatibilité Universelle
                </h3>
                <p class="text-slate-600 dark:text-slate-400">
                  Compatible avec tous les simulateurs majeurs (PC, Xbox,
                  PlayStation)
                </p>
              </div>
            </div>

            <div class="flex items-start space-x-4">
              <div
                class="flex-shrink-0 w-12 h-12 bg-primary-500/20 rounded-lg flex items-center justify-center"
              >
                <svg
                  class="w-6 h-6 text-primary-500"
                  fill="none"
                  viewBox="0 0 24 24"
                  stroke="currentColor"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M5 13l4 4L19 7"
                  />
                </svg>
              </div>
              <div>
                <h3 class="font-semibold text-slate-900 dark:text-white mb-1">
                  Support Technique Dédié
                </h3>
                <p class="text-slate-600 dark:text-slate-400">
                  Une équipe à votre écoute pour vous accompagner
                </p>
              </div>
            </div>
          </div>

          <div class="pt-4">
            <Button variant="primary" @click="scrollToSection('features')">
              Découvrir les fonctionnalités
            </Button>
          </div>
        </div>

        <!-- Image Placeholder -->
        <div class="relative">
          <Card variant="glass" hoverable>
            <div
              class="aspect-square bg-gradient-to-br from-primary-500/20 to-primary-600/20 rounded-lg flex items-center justify-center"
            >
              <svg
                class="w-32 h-32 text-primary-500/40"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="1"
                  d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"
                />
              </svg>
            </div>
          </Card>

          <!-- Floating Stats -->
          <div
            class="absolute -bottom-6 -right-6 glass-strong rounded-xl p-4 shadow-xl"
          >
            <div class="text-center">
              <div class="text-3xl font-bold text-primary-500">500+</div>
              <div class="text-sm text-slate-600 dark:text-slate-400">
                Clients satisfaits
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import Button from "@/components/ui/Button.vue";
import Card from "@/components/ui/Card.vue";
import { useSmoothScroll } from "@/composables/useSmoothScroll";

const { scrollToSection } = useSmoothScroll();
</script>
