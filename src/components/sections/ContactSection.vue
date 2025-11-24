<template>
  <section id="contact" class="section-padding bg-white dark:bg-slate-900">
    <div class="container-custom">
      <!-- Section Header -->
      <div class="text-center max-w-3xl mx-auto mb-16">
        <h2
          class="text-4xl md:text-5xl font-bold text-slate-900 dark:text-white mb-4"
        >
          Contactez
          <span class="text-gradient"> Nous</span>
        </h2>
        <p class="text-lg text-slate-600 dark:text-slate-300">
          Une question ? Un projet personnalisé ? Notre équipe est là pour vous
          répondre
        </p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 max-w-6xl mx-auto">
        <!-- Contact Form -->
        <Card variant="solid">
          <form @submit.prevent="handleSubmit" class="space-y-6">
            <!-- Name -->
            <div>
              <label
                for="name"
                class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-2"
              >
                Nom complet *
              </label>
              <input
                id="name"
                v-model="formData.name"
                type="text"
                required
                class="w-full px-4 py-3 rounded-lg border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-800 text-slate-900 dark:text-white focus:ring-2 focus:ring-primary-500 focus:border-transparent transition-all"
                placeholder="Jean Dupont"
              />
            </div>

            <!-- Email -->
            <div>
              <label
                for="email"
                class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-2"
              >
                Email *
              </label>
              <input
                id="email"
                v-model="formData.email"
                type="email"
                required
                class="w-full px-4 py-3 rounded-lg border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-800 text-slate-900 dark:text-white focus:ring-2 focus:ring-primary-500 focus:border-transparent transition-all"
                placeholder="jean.dupont@example.com"
              />
            </div>

            <!-- Subject -->
            <div>
              <label
                for="subject"
                class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-2"
              >
                Sujet *
              </label>
              <select
                id="subject"
                v-model="formData.subject"
                required
                class="w-full px-4 py-3 rounded-lg border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-800 text-slate-900 dark:text-white focus:ring-2 focus:ring-primary-500 focus:border-transparent transition-all"
              >
                <option value="">Sélectionnez un sujet</option>
                <option value="kit">Commande Kit DIY</option>
                <option value="plugplay">Commande Plug & Play</option>
                <option value="custom">Projet personnalisé</option>
                <option value="support">Support technique</option>
                <option value="other">Autre</option>
              </select>
            </div>

            <!-- Message -->
            <div>
              <label
                for="message"
                class="block text-sm font-medium text-slate-700 dark:text-slate-300 mb-2"
              >
                Message *
              </label>
              <textarea
                id="message"
                v-model="formData.message"
                required
                rows="5"
                class="w-full px-4 py-3 rounded-lg border border-slate-300 dark:border-slate-600 bg-white dark:bg-slate-800 text-slate-900 dark:text-white focus:ring-2 focus:ring-primary-500 focus:border-transparent transition-all resize-none"
                placeholder="Décrivez votre demande..."
              ></textarea>
            </div>

            <!-- Submit Button -->
            <Button
              type="submit"
              variant="primary"
              size="lg"
              class="w-full"
              :loading="isSubmitting"
            >
              {{ isSubmitting ? "Envoi en cours..." : "Envoyer le message" }}
            </Button>

            <!-- Success Message -->
            <Transition name="fade">
              <div
                v-if="showSuccess"
                class="p-4 bg-green-100 dark:bg-green-900/30 border border-green-500 rounded-lg text-green-700 dark:text-green-400 text-center"
              >
                ✓ Message envoyé avec succès ! Nous vous répondrons dans les
                plus brefs délais.
              </div>
            </Transition>
          </form>
        </Card>

        <!-- Contact Info -->
        <div class="space-y-8">
          <!-- Info Cards -->
          <Card variant="glass">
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
                    d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"
                  />
                </svg>
              </div>
              <div>
                <h3 class="font-semibold text-slate-900 dark:text-white mb-1">
                  Email
                </h3>
                <a
                  href="mailto:contact@simcontrol.fr"
                  class="text-primary-500 hover:text-primary-600 transition-colors"
                >
                  contact@simcontrol.fr
                </a>
              </div>
            </div>
          </Card>

          <Card variant="glass">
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
                    d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"
                  />
                </svg>
              </div>
              <div>
                <h3 class="font-semibold text-slate-900 dark:text-white mb-1">
                  Horaires
                </h3>
                <p class="text-slate-600 dark:text-slate-400">
                  Lun - Ven : 9h - 18h
                </p>
                <p class="text-slate-600 dark:text-slate-400">
                  Sam : 10h - 16h
                </p>
              </div>
            </div>
          </Card>

          <Card variant="glass">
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
                    d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"
                  />
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"
                  />
                </svg>
              </div>
              <div>
                <h3 class="font-semibold text-slate-900 dark:text-white mb-1">
                  Localisation
                </h3>
                <p class="text-slate-600 dark:text-slate-400">France</p>
                <p class="text-slate-600 dark:text-slate-400">
                  Expédition internationale disponible
                </p>
              </div>
            </div>
          </Card>

          <!-- FAQ Link -->
          <Card variant="solid" class="bg-gradient-primary text-white">
            <div class="text-center space-y-3">
              <h3 class="text-xl font-semibold">Questions fréquentes ?</h3>
              <p class="text-sm opacity-90">
                Consultez notre FAQ pour trouver rapidement des réponses à vos
                questions
              </p>
              <button
                class="px-6 py-2 bg-white text-primary-500 rounded-lg font-semibold hover:bg-slate-100 transition-colors"
              >
                Voir la FAQ
              </button>
            </div>
          </Card>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, reactive } from "vue";
import Button from "@/components/ui/Button.vue";
import Card from "@/components/ui/Card.vue";

const isSubmitting = ref(false);
const showSuccess = ref(false);

const formData = reactive({
  name: "",
  email: "",
  subject: "",
  message: "",
});

const handleSubmit = async () => {
  isSubmitting.value = true;

  // Simulate API call - Replace with actual backend integration
  await new Promise((resolve) => setTimeout(resolve, 1500));

  // Show success message
  showSuccess.value = true;
  isSubmitting.value = false;

  // Reset form
  formData.name = "";
  formData.email = "";
  formData.subject = "";
  formData.message = "";

  // Hide success message after 5 seconds
  setTimeout(() => {
    showSuccess.value = false;
  }, 5000);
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
