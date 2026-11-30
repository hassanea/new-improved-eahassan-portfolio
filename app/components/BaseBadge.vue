<template>
  <span v-if="content === 'internship'" class="badge" :class="contentClasses">
    <span class="mr-2">
      <lazy-font-awesome icon="fa-solid fa-brain-circuit" />
    </span>
    {{ contentCasing }}
  </span>
  <span
    v-else-if="content === 'personal'"
    class="badge"
    :class="contentClasses"
  >
    <span class="mr-2">
      <lazy-font-awesome icon="fa-solid fa-hourglass" />
    </span>
    {{ contentCasing }}
  </span>
  <span v-else-if="content === 'college'" class="badge" :class="contentClasses">
    <span class="mr-2"> <lazy-font-awesome icon="fa-solid fa-diploma" /> </span>
    {{ contentCasing }}
  </span>
  <span v-else-if="content === 'udemy'" class="badge" :class="contentClasses">
    <span class="mr-2">
      <lazy-nuxt-img
        :src="udemyImageSource"
        alt=""
        provider="imagekit"
        width="20"
        height="20"
        class="mr-1 ml-auto inline-block h-5 w-5"
      />
    </span>
    {{ contentCasing }}
  </span>
  <span v-else-if="content === 'udacity'" class="badge" :class="contentClasses">
    <span class="mr-2">
      <lazy-nuxt-img
        :src="udacityImageSource"
        alt=""
        provider="imagekit"
        width="20"
        height="20"
        class="mr-1 ml-auto inline-block h-5 w-5"
      />
    </span>
    {{ contentCasing }}
  </span>
  <span v-else-if="content === 'work'" class="badge" :class="contentClasses">
    <span class="mr-2">
      <lazy-font-awesome icon="fa-solid fa-briefcase" />
    </span>
    {{ contentCasing }}
  </span>
  <span v-else class="badge" :class="contentClasses">
    {{ contentCasing }}
  </span>
</template>

<script setup>
defineOptions({
  name: "BaseBadge",
});

const props = defineProps({
  content: {
    type: String,
    required: false,
    default: "html",
  },
});

const contentClasses = computed(() => {
  return {
    html: props.content === "html",
    css: props.content === "css",
    javascript: props.content === "javascript",
    typescript: props.content === "typescript",
    dom: props.content === "dom",
    jquery: props.content === "jquery",
    node: props.content === "node",
    express: props.content === "express",
    vue: props.content === "vue",
    pinia: props.content === "pinia",
    harlem: props.content === "harlem",
    vaxee: props.content === "vaxee",
    react: props.content === "react",
    redux: props.content === "redux",
    nuxt: props.content === "nuxt",
    next: props.content === "next",
    bootstrap: props.content === "bootstrap",
    tailwind: props.content === "tailwind",
    supabase: props.content === "supabase",
    planetscale: props.content === "planetscale",
    python: props.content === "python",
    php: props.content === "php",
    sql: props.content === "sql",
    sqlite: props.content === "sqlite",
    mysql: props.content === "mysql",
    postgresql: props.content === "postgresql",
    mariadb: props.content === "mariadb",
    oracledb: props.content === "oracledb",
    sqlserver: props.content === "sqlserver",
    firebase: props.content === "firebase",
    mongodb: props.content === "mongodb",
    django: props.content === "django",
    aws: props.content === "aws",
    adobe: props.content === "adobe",
    internship: props.content === "internship",
    personal: props.content === "personal",
    college: props.content === "college",
    udemy: props.content === "udemy",
    udacity: props.content === "udacity",
    work: props.content === "work",
  };
});

const contentCasing = computed(() => {
  return props.content.toUpperCase();
});

const udemyImageSource = computed(() => {
  return `/icons/udemy-logo.svg`;
});

const udacityImageSource = computed(() => {
  return `/icons/udacity-logo.svg`;
});
</script>

<style lang="css" scoped>
@import "../assets/css/main.css";
.badge {
  @apply inline-flex rounded-md border-2 border-solid border-primary p-2 text-center font-bold;
}
.goog-cloud {
  @apply bg-google;
}
/* .netlify {
    @apply 
  } */
</style>
