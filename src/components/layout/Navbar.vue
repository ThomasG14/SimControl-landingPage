<template>
  <nav class="fixed top-0 left-0 right-0 z-50 glass-strong shadow-lg">
    <div class="container-custom px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-20">
        <!-- Logo -->
        <div class="flex-shrink-0">
          <a
            href="#landing"
            @click.prevent="scrollToSection('landing')"
            class="flex items-center space-x-2"
          >
            <div
              class="w-10 h-10 bg-gradient-primary rounded-lg flex items-center justify-center"
            >
              <span class="text-white font-bold text-xl">SC</span>
            </div>
            <span class="text-xl font-bold text-slate-900 dark:text-white"
              >SimControl</span
            >
          </a>
        </div>

        <!-- Desktop Navigation -->
        <div class="hidden md:flex items-center space-x-8">
          <a
            v-for="item in navItems"
            :key="item.id"
            :href="`#${item.id}`"
            @click.prevent="scrollToSection(item.id)"
            :class="[
              'text-sm font-medium transition-colors duration-200 hover:text-primary-500',
              activeSection === item.id
                ? 'text-primary-500'
                : 'text-slate-700 dark:text-slate-300',
            ]"
          >
            {{ item.label }}
          </a>
        </div>

        <!-- Theme Toggle & Mobile Menu Button -->
        <div class="flex items-center space-x-4">
          <!-- Theme Toggle -->
          <button
            @click="toggleTheme"
            class="p-2 rounded-lg hover:bg-slate-200 dark:hover:bg-slate-700 transition-colors duration-200"
            aria-label="Toggle theme"
          >
            <svg
              v-if="isDark"
              class="w-6 h-6 text-yellow-500"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"
              />
            </svg>
            <svg
              v-else
              class="w-6 h-6 text-slate-700"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"
              />
            </svg>
          </button>

          <!-- Mobile Menu Button -->
          <button
            @click="mobileMenuOpen = !mobileMenuOpen"
            class="md:hidden p-2 rounded-lg hover:bg-slate-200 dark:hover:bg-slate-700 transition-colors duration-200"
            aria-label="Toggle menu"
          >
            <svg
              v-if="!mobileMenuOpen"
              class="w-6 h-6"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M4 6h16M4 12h16M4 18h16"
              />
            </svg>
            <svg
              v-else
              class="w-6 h-6"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M6 18L18 6M6 6l12 12"
              />
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Menu -->
    <div
      v-show="mobileMenuOpen"
      class="md:hidden glass-strong border-t border-white/20 dark:border-slate-700/50"
    >
      <div class="px-4 py-4 space-y-3">
        <a
          v-for="item in navItems"
          :key="item.id"
          :href="`#${item.id}`"
          @click.prevent="handleMobileClick(item.id)"
          :class="[
            'block px-4 py-2 rounded-lg text-base font-medium transition-colors duration-200',
            activeSection === item.id
              ? 'bg-primary-500 text-white'
              : 'text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700',
          ]"
        >
          {{ item.label }}
        </a>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { ref } from "vue";
import { useTheme } from "@/composables/useTheme";
import { useSmoothScroll } from "@/composables/useSmoothScroll";

const { isDark, toggleTheme } = useTheme();
const { activeSection, scrollToSection } = useSmoothScroll();

const mobileMenuOpen = ref(false);

const navItems = [
  { id: "landing", label: "Accueil" },
  { id: "home", label: "Présentation" },
  { id: "features", label: "Fonctionnalités" },
  { id: "gallery", label: "Galerie" },
  { id: "pricing", label: "Tarifs" },
  { id: "contact", label: "Contact" },
];

const handleMobileClick = (sectionId) => {
  scrollToSection(sectionId);
  mobileMenuOpen.value = false;
};
</script>
