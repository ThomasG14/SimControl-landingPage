<template>
  <button
    :class="buttonClasses"
    :disabled="loading || disabled"
    @click="$emit('click', $event)"
  >
    <span
      v-if="loading"
      class="inline-block w-5 h-5 border-2 border-white border-t-transparent rounded-full animate-spin mr-2"
    ></span>
    <slot />
  </button>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
  variant: {
    type: String,
    default: "primary",
    validator: (value) => ["primary", "secondary", "outline"].includes(value),
  },
  size: {
    type: String,
    default: "md",
    validator: (value) => ["sm", "md", "lg"].includes(value),
  },
  loading: {
    type: Boolean,
    default: false,
  },
  disabled: {
    type: Boolean,
    default: false,
  },
});

defineEmits(["click"]);

const buttonClasses = computed(() => {
  const base =
    "inline-flex items-center justify-center font-semibold rounded-lg transition-all duration-300 transform disabled:opacity-50 disabled:cursor-not-allowed";

  const variants = {
    primary:
      "bg-primary-500 hover:bg-primary-600 text-white hover:scale-105 hover:shadow-lg hover:shadow-primary-500/50",
    secondary:
      "bg-slate-700 hover:bg-slate-600 dark:bg-slate-600 dark:hover:bg-slate-500 text-white hover:scale-105",
    outline:
      "bg-transparent border-2 border-primary-500 text-primary-500 dark:text-primary-400 hover:bg-primary-500 hover:text-white hover:scale-105",
  };

  const sizes = {
    sm: "px-4 py-2 text-sm",
    md: "px-6 py-3 text-base",
    lg: "px-8 py-4 text-lg",
  };

  return `${base} ${variants[props.variant]} ${sizes[props.size]}`;
});
</script>
