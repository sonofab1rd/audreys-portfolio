<script setup lang="ts">
// Create Article type
import {useStrapiBaseUrl} from "~/composables/useStrapiBaseUrl";

type Article = {
  id: number;
  title: string;
  content: string;
  publishedAt: string;
  cover: {
    url: string;
  };
};

const baseUrl  = useStrapiBaseUrl();

const {find} = useStrapi();
const { data: articles } = await find<Article>('articles', {populate:'*'});

// Format date
const formatDate = (date: string) => {
  const options: any = { year: "numeric", month: "2-digit", day: "2-digit" };
  return new Date(date).toLocaleDateString("en-US", options);
};
</script>

<template>
  <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
    <h1 class="text-5xl font-extrabold mb-12 text-center">
      Nuxt.js and Strapi Integration
    </h1>

    <section aria-labelledby="articles-title">
      <h2 id="articles-title" class="sr-only">Latest Articles</h2>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-y-12 gap-x-6">
        <article
            v-for="(article, index) in articles"
            :key="article.id"
            :class="[
              'w-full max-w-sm flex flex-col bg-white dark:bg-gray-900 rounded-2xl shadow-sm overflow-hidden border border-gray-100 dark:border-gray-800',
              index % 2 === 0 ? 'md:justify-self-end md:text-left' : 'md:justify-self-start md:text-left'
            ]"
        >
          <div class="relative h-56 w-full overflow-hidden">
            <NuxtImg
                :src="`${baseUrl}${article.cover.url}`"
                :alt="article.title"
                class="w-full h-full object-cover"
            />
          </div>

          <div class="p-6 flex flex-col gap-3">
            <p class="text-xs font-medium text-gray-500 uppercase tracking-wider">
              {{ formatDate(article.publishedAt) }}
            </p>

            <h3 class="text-2xl font-bold text-gray-900 dark:text-white">
              {{ article.title }}
            </h3>
          </div>
        </article>
      </div>
    </section>
  </main>
</template>

<style scoped>

</style>