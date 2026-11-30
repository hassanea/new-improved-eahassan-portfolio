<template>
  <base-section
    id="service"
    class="bg-light px-0 py-5 text-light md:p-8 lg:p-10 xl:p-12 2xl:p-12.5 dark:bg-secondary"
  >
    <template #default>
      <grid :cols="1" class="h-auto w-full">
        <h2
          class="text-heading my-3 text-center font-sans text-[1.375rem] leading-normal font-bold not-italic md:my-4 md:text-2xl lg:my-5 dark:text-light"
        >
          My Services:
        </h2>
        <grid
          tag="ul"
          :cols="3"
          class="h-auto w-full place-content-center place-items-center gap-3 md:gap-4"
        >
          <base-service-card
            v-for="service in services"
            :key="service.name.toLowerCase()"
            :service
          />
        </grid>
      </grid>
    </template>
  </base-section>
</template>

<script setup>
import BaseSection from "@/components/BaseSection.vue";
import BaseServiceCard from "@/components/BaseServiceCard.vue";
const props = defineProps({
  services: {
    type: Array,
    required: true,
    default: () => {
      return [];
    },
  },
});
</script>
