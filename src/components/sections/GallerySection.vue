<template>
  <section id="gallery" class="section-padding bg-white dark:bg-slate-900">
    <div class="container-custom">
      <!-- Section Header -->
      <div class="text-center max-w-3xl mx-auto mb-16">
        <h2
          class="text-4xl md:text-5xl font-bold text-slate-900 dark:text-white mb-4"
        >
          Galerie
          <span class="text-gradient"> Photos</span>
        </h2>
        <p class="text-lg text-slate-600 dark:text-slate-300">
          Découvrez nos boîtiers de commande en détail
        </p>
      </div>

      <!-- Gallery Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <div
          v-for="(image, index) in galleryImages"
          :key="index"
          @click="openLightbox(index)"
          class="group relative overflow-hidden rounded-xl cursor-pointer transform transition-all duration-300 hover:scale-105"
        >
          <div
            class="aspect-square bg-gradient-to-br from-slate-200 to-slate-300 dark:from-slate-700 dark:to-slate-800 flex items-center justify-center"
          >
            <!-- Placeholder Icon -->
            <svg
              class="w-16 h-16 text-slate-400 dark:text-slate-600"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="1.5"
                d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"
              />
            </svg>
          </div>

          <!-- Overlay -->
          <div
            class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-end"
          >
            <div class="p-4 text-white">
              <h3 class="font-semibold">{{ image.title }}</h3>
              <p class="text-sm text-slate-200">{{ image.description }}</p>
            </div>
          </div>
        </div>
      </div>

      <!-- Lightbox Modal -->
      <Teleport to="body">
        <Transition name="fade">
          <div
            v-if="lightboxOpen"
            @click="closeLightbox"
            class="fixed inset-0 z-50 bg-black/90 flex items-center justify-center p-4"
          >
            <button
              @click="closeLightbox"
              class="absolute top-4 right-4 text-white hover:text-primary-400 transition-colors"
            >
              <svg
                class="w-8 h-8"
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

            <div @click.stop class="max-w-5xl w-full">
              <div
                class="aspect-video bg-gradient-to-br from-slate-700 to-slate-800 rounded-lg flex items-center justify-center"
              >
                <svg
                  class="w-32 h-32 text-slate-600"
                  fill="none"
                  viewBox="0 0 24 24"
                  stroke="currentColor"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="1"
                    d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"
                  />
                </svg>
              </div>

              <div class="mt-4 text-center text-white">
                <h3 class="text-2xl font-semibold mb-2">
                  {{ galleryImages[currentImageIndex]?.title }}
                </h3>
                <p class="text-slate-300">
                  {{ galleryImages[currentImageIndex]?.description }}
                </p>
              </div>

              <!-- Navigation Arrows -->
              <div class="flex justify-between mt-6">
                <button
                  @click.stop="previousImage"
                  class="p-3 bg-white/10 hover:bg-white/20 rounded-lg transition-colors"
                >
                  <svg
                    class="w-6 h-6 text-white"
                    fill="none"
                    viewBox="0 0 24 24"
                    stroke="currentColor"
                  >
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                      d="M15 19l-7-7 7-7"
                    />
                  </svg>
                </button>
                <button
                  @click.stop="nextImage"
                  class="p-3 bg-white/10 hover:bg-white/20 rounded-lg transition-colors"
                >
                  <svg
                    class="w-6 h-6 text-white"
                    fill="none"
                    viewBox="0 0 24 24"
                    stroke="currentColor"
                  >
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                      d="M9 5l7 7-7 7"
                    />
                  </svg>
                </button>
              </div>
            </div>
          </div>
        </Transition>
      </Teleport>
    </div>
  </section>
</template>

<script setup>
import { ref } from "vue";

const lightboxOpen = ref(false);
const currentImageIndex = ref(0);

const galleryImages = [
  {
    title: "Vue d'ensemble",
    description: "Le boîtier complet avec tous ses composants",
  },
  {
    title: "Détail des boutons",
    description: "Boutons tactiles de haute qualité",
  },
  {
    title: "Encodeurs rotatifs",
    description: "Encodeurs précis pour un contrôle fin",
  },
  { title: "Connectique", description: "Port USB-C pour une connexion fiable" },
  { title: "Éclairage RGB", description: "Rétroéclairage personnalisable" },
  { title: "Montage", description: "Installation facile sur votre setup" },
];

const openLightbox = (index) => {
  currentImageIndex.value = index;
  lightboxOpen.value = true;
};

const closeLightbox = () => {
  lightboxOpen.value = false;
};

const nextImage = () => {
  currentImageIndex.value =
    (currentImageIndex.value + 1) % galleryImages.length;
};

const previousImage = () => {
  currentImageIndex.value =
    (currentImageIndex.value - 1 + galleryImages.length) % galleryImages.length;
};
</script>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
