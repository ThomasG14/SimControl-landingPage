<template>
  <section id="features" class="section-padding gradient-bg">
    <div class="container-custom">
      <!-- Section Header -->
      <div class="text-center max-w-3xl mx-auto mb-16">
        <h2
          class="text-4xl md:text-5xl font-bold text-slate-900 dark:text-white mb-4"
        >
          Fonctionnalités
          <span class="text-gradient"> Avancées</span>
        </h2>
        <p class="text-lg text-slate-600 dark:text-slate-300">
          Des technologies de pointe pour une expérience de simulation immersive
          et réaliste
        </p>
      </div>

      <!-- Features Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <Card
          v-for="feature in features"
          :key="feature.title"
          variant="glass"
          hoverable
        >
          <div class="text-center space-y-4">
            <!-- Icon -->
            <div
              class="w-16 h-16 mx-auto bg-gradient-primary rounded-xl flex items-center justify-center transform transition-transform duration-300 hover:scale-110"
            >
              <component :is="feature.icon" class="w-8 h-8 text-white" />
            </div>

            <!-- Title -->
            <h3 class="text-xl font-semibold text-slate-900 dark:text-white">
              {{ feature.title }}
            </h3>

            <!-- Description -->
            <p class="text-slate-600 dark:text-slate-400">
              {{ feature.description }}
            </p>
          </div>
        </Card>
      </div>

      <!-- Additional Info -->
      <div class="mt-16 text-center">
        <Card variant="solid" class="max-w-4xl mx-auto">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="text-center">
              <div class="text-4xl font-bold text-primary-500 mb-2">32</div>
              <div class="text-slate-600 dark:text-slate-400">
                Boutons programmables
              </div>
            </div>
            <div class="text-center">
              <div class="text-4xl font-bold text-primary-500 mb-2">8</div>
              <div class="text-slate-600 dark:text-slate-400">
                Encodeurs rotatifs
              </div>
            </div>
            <div class="text-center">
              <div class="text-4xl font-bold text-primary-500 mb-2">USB-C</div>
              <div class="text-slate-600 dark:text-slate-400">
                Connexion rapide
              </div>
            </div>
          </div>
        </Card>
      </div>
    </div>
  </section>
</template>

<script setup>
import { h } from "vue";
import Card from "@/components/ui/Card.vue";

// Icon components as render functions
const IconBolt = (props) =>
  h(
    "svg",
    { ...props, fill: "none", viewBox: "0 0 24 24", stroke: "currentColor" },
    [
      h("path", {
        "stroke-linecap": "round",
        "stroke-linejoin": "round",
        "stroke-width": "2",
        d: "M13 10V3L4 14h7v7l9-11h-7z",
      }),
    ]
  );

const IconCog = (props) =>
  h(
    "svg",
    { ...props, fill: "none", viewBox: "0 0 24 24", stroke: "currentColor" },
    [
      h("path", {
        "stroke-linecap": "round",
        "stroke-linejoin": "round",
        "stroke-width": "2",
        d: "M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z",
      }),
      h("path", {
        "stroke-linecap": "round",
        "stroke-linejoin": "round",
        "stroke-width": "2",
        d: "M15 12a3 3 0 11-6 0 3 3 0 016 0z",
      }),
    ]
  );

const IconChip = (props) =>
  h(
    "svg",
    { ...props, fill: "none", viewBox: "0 0 24 24", stroke: "currentColor" },
    [
      h("path", {
        "stroke-linecap": "round",
        "stroke-linejoin": "round",
        "stroke-width": "2",
        d: "M9 3v2m6-2v2M9 19v2m6-2v2M5 9H3m2 6H3m18-6h-2m2 6h-2M7 19h10a2 2 0 002-2V7a2 2 0 00-2-2H7a2 2 0 00-2 2v10a2 2 0 002 2zM9 9h6v6H9V9z",
      }),
    ]
  );

const IconWifi = (props) =>
  h(
    "svg",
    { ...props, fill: "none", viewBox: "0 0 24 24", stroke: "currentColor" },
    [
      h("path", {
        "stroke-linecap": "round",
        "stroke-linejoin": "round",
        "stroke-width": "2",
        d: "M8.111 16.404a5.5 5.5 0 017.778 0M12 20h.01m-7.08-7.071c3.904-3.905 10.236-3.905 14.141 0M1.394 9.393c5.857-5.857 15.355-5.857 21.213 0",
      }),
    ]
  );

const IconShield = (props) =>
  h(
    "svg",
    { ...props, fill: "none", viewBox: "0 0 24 24", stroke: "currentColor" },
    [
      h("path", {
        "stroke-linecap": "round",
        "stroke-linejoin": "round",
        "stroke-width": "2",
        d: "M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z",
      }),
    ]
  );

const IconPuzzle = (props) =>
  h(
    "svg",
    { ...props, fill: "none", viewBox: "0 0 24 24", stroke: "currentColor" },
    [
      h("path", {
        "stroke-linecap": "round",
        "stroke-linejoin": "round",
        "stroke-width": "2",
        d: "M11 4a2 2 0 114 0v1a1 1 0 001 1h3a1 1 0 011 1v3a1 1 0 01-1 1h-1a2 2 0 100 4h1a1 1 0 011 1v3a1 1 0 01-1 1h-3a1 1 0 01-1-1v-1a2 2 0 10-4 0v1a1 1 0 01-1 1H7a1 1 0 01-1-1v-3a1 1 0 00-1-1H4a2 2 0 110-4h1a1 1 0 001-1V7a1 1 0 011-1h3a1 1 0 001-1V4z",
      }),
    ]
  );

const features = [
  {
    icon: IconBolt,
    title: "Réponse Instantanée",
    description:
      "Temps de réponse ultra-rapide de 1ms pour une précision maximale dans vos actions",
  },
  {
    icon: IconCog,
    title: "Configuration Avancée",
    description:
      "Logiciel de configuration intuitif pour personnaliser chaque bouton et axe",
  },
  {
    icon: IconChip,
    title: "Processeur Haute Performance",
    description:
      "Microcontrôleur 32-bit pour un traitement rapide et fiable des commandes",
  },
  {
    icon: IconWifi,
    title: "Plug & Play",
    description:
      "Reconnaissance automatique par tous les systèmes, aucun driver nécessaire",
  },
  {
    icon: IconShield,
    title: "Construction Robuste",
    description:
      "Boîtier en aluminium anodisé et composants de qualité industrielle",
  },
  {
    icon: IconPuzzle,
    title: "Modulaire",
    description:
      "Système modulaire permettant d'ajouter ou retirer des composants facilement",
  },
];
</script>
