<script setup lang="ts">
type Feature = {
  id: number,
  headline: string;
  title: string;
  description: string;
  image:{
    url:string
  };
};

const baseUrl = useStrapiBaseUrl();

const {findOne} = useStrapi();
const {data:feature} = await findOne<Feature>('feature','', {populate:'*'})
</script>

<template>
  <UPageHero
      :title="feature.title"
      :description="feature.description"
      :headline="feature.headline"
  >
    <template #top>
      <div class="flex justify-center">
    <NuxtImg
        :src="`${baseUrl}${feature?.image?.url}`"
        alt="App screenshot"
        class="rounded-lg shadow-2xl ring ring-default mt-8"
    />
      </div>
    </template>
  </UPageHero>
</template>

<style scoped>

</style>