<template>
  <div
    v-if="tag === 'div'"
    class="grid"
    :class="[gridRowClasses, gridColumnClasses]"
  >
    <slot />
  </div>
  <ul v-else class="grid" :class="[gridRowClasses, gridColumnClasses]">
    <slot />
  </ul>
</template>

<script setup lang="ts">
const props = defineProps({
  tag: {
    type: String,
    required: false,
    default: "div",
    validator(value: string) {
      return ["div", "ul"].includes(value);
    },
  },
  rows: {
    type: Number,
    required: false,
    default: 1,
    validator(value: number) {
      return Number.isInteger(value) && value > 0;
    },
  },
  cols: {
    type: [Number, String],
    required: false,
    default: 1,
    validator(value: number | string) {
      return (
        typeof value === "string" || (Number.isInteger(value) && value > 0)
      );
    },
  },
});

const gridColumnClasses = computed(() => {
  return {
    "grid-cols-1": props.cols === 1,
    "grid-cols-1 md:grid-cols-2": props.cols === 2,
    "grid-cols-1 md:grid-cols-2 lg:grid-cols-3": props.cols === 3,
    "grid-cols-1 md:grid-cols-2 xl:grid-cols-3": props.cols === "project-grid",
  };
});

const gridRowClasses = computed(() => {
  return {
    "grid-rows-1": props.rows === 1,
    "grid-rows-1 md:grid-rows-2": props.rows === 2,
  };
});
</script>

<style lang="css" scoped></style>
