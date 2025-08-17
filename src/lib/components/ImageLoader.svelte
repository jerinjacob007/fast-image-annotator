<script lang="ts">
  import { createEventDispatcher } from 'svelte';

  const dispatch = createEventDispatcher<{ load: string }>();

  let urlInputValue = '';
  let isLoadingFromUrl = false;
  let errorMessage = '';

  function handleFileUpload(event: Event) {
    errorMessage = '';
    const target = event.target as HTMLInputElement;
    const file = target.files?.[0];
    if (file) {
      if (!file.type.startsWith('image/')) {
        errorMessage = 'Invalid file type. Please select an image.';
        return;
      }
      const reader = new FileReader();
      reader.onload = () => {
        dispatch('load', reader.result as string);
      };
      reader.readAsDataURL(file);
    }
  }

  async function handleUrlLoad() {
    errorMessage = '';
    if (!urlInputValue) {
        errorMessage = 'Please enter a URL.';
        return;
    }

    isLoadingFromUrl = true;
    try {
      // We use a proxy to get around CORS issues. A more robust solution might be a dedicated backend endpoint.
      // For this hack, I'll use a public CORS-anywhere proxy. This is not for production use.
      const response = await fetch(`https://api.allorigins.win/raw?url=${encodeURIComponent(urlInputValue)}`);
      if (!response.ok) {
        throw new Error('Failed to fetch image.');
      }
      const blob = await response.blob();
      if (!blob.type.startsWith('image/')) {
          throw new Error('The URL does not point to a valid image.');
      }
      const reader = new FileReader();
      reader.onload = () => {
        dispatch('load', reader.result as string);
      };
      reader.readAsDataURL(blob);
    } catch (error) {
      errorMessage = error instanceof Error ? error.message : 'An unknown error occurred.';
    } finally {
      isLoadingFromUrl = false;
    }
  }

  function handlePaste(event: ClipboardEvent) {
    errorMessage = '';
    const items = event.clipboardData?.items;
    if (!items) return;

    for (let i = 0; i < items.length; i++) {
      if (items[i].type.indexOf('image') !== -1) {
        event.preventDefault();
        const blob = items[i].getAsFile();
        if (blob) {
          const reader = new FileReader();
          reader.onload = () => {
            dispatch('load', reader.result as string);
          };
          reader.readAsDataURL(blob);
        }
        return; // Stop after finding the first image
      }
    }
  }
</script>

<svelte:window on:paste={handlePaste} />

<div class="card">
  <h1>Image Editor</h1>
  <p>Start by getting an image on the canvas</p>

  <div class="upload-option">
    <label for="file-upload" class="button">Upload Image</label>
    <input id="file-upload" type="file" accept="image/*" on:change={handleFileUpload} />
  </div>

  <div class="divider">or</div>

  <div class="url-option">
    <input id="url-input" type="text" bind:value={urlInputValue} placeholder="Paste image URL" on:keydown={(e) => e.key === 'Enter' && handleUrlLoad()}/>
    <button on:click={handleUrlLoad} disabled={isLoadingFromUrl}>
      {#if isLoadingFromUrl}Loading...{:else}Load from URL{/if}
    </button>
  </div>

  <div class="divider">or</div>

  <p class="paste-text">Simply paste an image anywhere on the page (Ctrl+V)</p>

  {#if errorMessage}
    <p class="error">{errorMessage}</p>
  {/if}
</div>

<style>
  .card {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
    border: 2px dashed #ccc;
    border-radius: 12px;
    padding: 2rem;
    max-width: 450px;
    margin: 5rem auto;
    text-align: center;
    background-color: #f9f9f9;
  }
  h1 {
    margin: 0;
  }
  .button {
    display: inline-block;
    padding: 0.8rem 1.5rem;
    background-color: #007bff;
    color: white;
    border-radius: 8px;
    cursor: pointer;
    transition: background-color 0.2s;
  }
  .button:hover {
    background-color: #0056b3;
  }
  input[type="file"] {
    display: none;
  }
  .divider {
    font-weight: bold;
    color: #aaa;
  }
  .url-option {
    display: flex;
    width: 100%;
  }
  .url-option input {
    flex-grow: 1;
    padding: 0.8rem;
    border: 1px solid #ccc;
    border-radius: 8px 0 0 8px;
  }
  .url-option button {
    padding: 0.8rem 1rem;
    border: 1px solid #007bff;
    background-color: #007bff;
    color: white;
    border-radius: 0 8px 8px 0;
    cursor: pointer;
  }
  .paste-text {
    color: #666;
  }
  .error {
    color: red;
    margin-top: 1rem;
  }
</style>
