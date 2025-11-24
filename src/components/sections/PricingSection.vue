<template>
  <section id="pricing" class="section-padding gradient-bg">
    <div class="container-custom">
      <!-- Section Header -->
      <div class="text-center max-w-3xl mx-auto mb-16">
        <h2
          class="text-4xl md:text-5xl font-bold text-slate-900 dark:text-white mb-4"
        >
          Nos
          <span class="text-gradient"> Offres</span>
        </h2>
        <p class="text-lg text-slate-600 dark:text-slate-300">
          Choisissez la formule qui correspond à vos besoins et votre niveau
          d'expertise
        </p>
      </div>

      <!-- Pricing Cards -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 max-w-5xl mx-auto">
        <!-- Kit DIY -->
        <Card variant="solid" hoverable class="relative">
          <div class="text-center space-y-6 p-4">
            <!-- Badge -->
            <div
              class="inline-block px-4 py-1 bg-slate-200 dark:bg-slate-700 rounded-full text-sm font-medium text-slate-700 dark:text-slate-300"
            >
              Pour les passionnés
            </div>

            <!-- Title -->
            <h3 class="text-3xl font-bold text-slate-900 dark:text-white">
              En Kit
            </h3>

            <!-- Price -->
            <div class="space-y-2">
              <div class="text-5xl font-bold text-primary-500">299€</div>
              <p class="text-slate-600 dark:text-slate-400">HT</p>
            </div>

            <!-- Description -->
            <p class="text-slate-600 dark:text-slate-400">
              Assemblez vous-même votre boîtier de commande. Parfait pour les
              makers et les passionnés d'électronique.
            </p>

            <!-- Features -->
            <ul class="space-y-3 text-left">
              <li class="flex items-start space-x-3">
                <svg
                  class="w-6 h-6 text-primary-500 flex-shrink-0 mt-0.5"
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
                <span class="text-slate-700 dark:text-slate-300"
                  >Tous les composants inclus</span
                >
              </li>
              <li class="flex items-start space-x-3">
                <svg
                  class="w-6 h-6 text-primary-500 flex-shrink-0 mt-0.5"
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
                <span class="text-slate-700 dark:text-slate-300"
                  >PCB pré-assemblé et testé</span
                >
              </li>
              <li class="flex items-start space-x-3">
                <svg
                  class="w-6 h-6 text-primary-500 flex-shrink-0 mt-0.5"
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
                <span class="text-slate-700 dark:text-slate-300"
                  >Guide d'assemblage détaillé</span
                >
              </li>
              <li class="flex items-start space-x-3">
                <svg
                  class="w-6 h-6 text-primary-500 flex-shrink-0 mt-0.5"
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
                <span class="text-slate-700 dark:text-slate-300"
                  >Boîtier à imprimer en 3D (fichiers fournis)</span
                >
              </li>
              <li class="flex items-start space-x-3">
                <svg
                  class="w-6 h-6 text-primary-500 flex-shrink-0 mt-0.5"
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
                <span class="text-slate-700 dark:text-slate-300"
                  >Support communautaire</span
                >
              </li>
              <li class="flex items-start space-x-3">
                <svg
                  class="w-6 h-6 text-primary-500 flex-shrink-0 mt-0.5"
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
                <span class="text-slate-700 dark:text-slate-300"
                  >Logiciel de configuration</span
                >
              </li>
            </ul>

            <!-- CTA Button -->
            <div class="pt-4">
              <Button
                variant="outline"
                size="lg"
                class="w-full"
                @click="scrollToSection('contact')"
              >
                Commander le kit
              </Button>
            </div>
          </div>
        </Card>

        <!-- Plug & Play -->
        <Card
          variant="solid"
          hoverable
          class="relative border-2 border-primary-500"
        >
          <!-- Popular Badge -->
          <div class="absolute -top-4 left-1/2 transform -translate-x-1/2 z-10">
            <div
              class="px-6 py-2 bg-gradient-primary rounded-full text-white font-semibold text-sm shadow-lg whitespace-nowrap"
            >
              ⭐ Recommandé
            </div>
          </div>

          <div class="text-center space-y-6 p-4 pt-8">
            <!-- Badge -->
            <div
              class="inline-block px-4 py-1 bg-primary-500/20 rounded-full text-sm font-medium text-primary-600 dark:text-primary-400"
            >
              Prêt à l'emploi
            </div>

            <!-- Title -->
            <h3 class="text-3xl font-bold text-slate-900 dark:text-white">
              Plug & Play
            </h3>

            <!-- Price -->
            <div class="space-y-2">
              <div class="text-5xl font-bold text-primary-500">499€</div>
              <p class="text-slate-600 dark:text-slate-400">HT</p>
            </div>

            <!-- Description -->
            <p class="text-slate-600 dark:text-slate-400">
              Boîtier complet, assemblé et testé. Branchez et jouez
              immédiatement.
            </p>

            <!-- Features -->
            <ul class="space-y-3 text-left">
              <li class="flex items-start space-x-3">
                <svg
                  class="w-6 h-6 text-primary-500 flex-shrink-0 mt-0.5"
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
                <span class="text-slate-700 dark:text-slate-300"
                  >Boîtier assemblé et testé</span
                >
              </li>
              <li class="flex items-start space-x-3">
                <svg
                  class="w-6 h-6 text-primary-500 flex-shrink-0 mt-0.5"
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
                <span class="text-slate-700 dark:text-slate-300"
                  >Boîtier aluminium anodisé premium</span
                >
              </li>
              <li class="flex items-start space-x-3">
                <svg
                  class="w-6 h-6 text-primary-500 flex-shrink-0 mt-0.5"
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
                <span class="text-slate-700 dark:text-slate-300"
                  >Éclairage RGB personnalisable</span
                >
              </li>
              <li class="flex items-start space-x-3">
                <svg
                  class="w-6 h-6 text-primary-500 flex-shrink-0 mt-0.5"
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
                <span class="text-slate-700 dark:text-slate-300"
                  >Câble USB-C premium 2m</span
                >
              </li>
              <li class="flex items-start space-x-3">
                <svg
                  class="w-6 h-6 text-primary-500 flex-shrink-0 mt-0.5"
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
                <span class="text-slate-700 dark:text-slate-300"
                  >Support technique prioritaire</span
                >
              </li>
              <li class="flex items-start space-x-3">
                <svg
                  class="w-6 h-6 text-primary-500 flex-shrink-0 mt-0.5"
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
                <span class="text-slate-700 dark:text-slate-300"
                  >Garantie 2 ans</span
                >
              </li>
            </ul>

            <!-- CTA Button -->
            <div class="pt-4">
              <Button
                variant="primary"
                size="lg"
                class="w-full"
                @click="scrollToSection('contact')"
              >
                Commander maintenant
              </Button>
            </div>
          </div>
        </Card>
      </div>

      <!-- Additional Info -->
      <div class="mt-12 text-center text-slate-600 dark:text-slate-400">
        <p class="text-sm">
          💳 Paiement sécurisé • 📦 Livraison gratuite en France • 🔄 Retour
          sous 14 jours
        </p>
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
