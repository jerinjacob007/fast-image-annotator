<script lang="ts">
  import ImageLoader from '$lib/components/ImageLoader.svelte';
  import Editor from '$lib/components/Editor.svelte';

  let imageUrl: string | null = null;

  function handleImageLoad(event: CustomEvent<string>) {
    imageUrl = event.detail;
  }

  function handleReset() {
    imageUrl = null;
  }
</script>

<main>
  {#if imageUrl}
    <Editor {imageUrl} on:reset={handleReset} />
  {:else}
    <ImageLoader on:load={handleImageLoad} />
  {/if}
</main>

<style>
  main {
    padding: 1rem;
    box-sizing: border-box;
    width: 100vw;
    height: 100vh;
  }
</style>
