<template>
  <div :class="cardClasses" class="rounded-xl p-6 transition-all duration-300">
    <slot />
  </div>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
  variant: {
    type: String,
    default: "glass",
    validator: (value) => ["glass", "solid", "bordered"].includes(value),
  },
  hoverable: {
    type: Boolean,
    default: false,
  },
});

const cardClasses = computed(() => {
  const variants = {
    glass: "glass",
    solid: "bg-white dark:bg-slate-800 shadow-lg",
    bordered:
      "bg-white dark:bg-slate-800 border-2 border-slate-200 dark:border-slate-700",
  };

  const hover = props.hoverable
    ? "hover:scale-105 hover:shadow-2xl cursor-pointer"
    : "";

  return `${variants[props.variant]} ${hover}`;
});
</script>
