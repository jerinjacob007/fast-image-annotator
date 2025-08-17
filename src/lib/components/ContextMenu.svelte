<script lang="ts">
    import { createEventDispatcher } from 'svelte';

    export let targetObject: fabric.Object | null;
    export let top = 0;
    export let left = 0;

    const dispatch = createEventDispatcher<{
        change: { property: string; value: any };
        delete: void;
    }>();

    // Reactive declarations to update local state when the targetObject changes
    $: strokeColor = targetObject?.stroke || (targetObject?.type === 'i-text' ? targetObject.fill : '#000000');
    $: strokeWidth = targetObject?.strokeWidth || 1;

    function handleChange(property: string, value: any) {
        dispatch('change', { property, value });
    }

    function handleDelete() {
        dispatch('delete');
    }
</script>

{#if targetObject}
<div class="context-menu" style="top: {top}px; left: {left}px;">
    <div class="prop">
        <label for="stroke-color">Color</label>
        <input
            type="color"
            id="stroke-color"
            value={strokeColor}
            on:input={(e) => handleChange(targetObject.type === 'i-text' ? 'fill' : 'stroke', e.currentTarget.value)}
        />
    </div>

    {#if targetObject.type !== 'i-text'}
    <div class="prop">
        <label for="stroke-width">Border</label>
        <input
            type="range"
            id="stroke-width"
            min="1"
            max="30"
            step="1"
            value={strokeWidth}
            on:input={(e) => handleChange('strokeWidth', parseInt(e.currentTarget.value, 10))}
        />
    </div>
    {/if}

    <button class="delete-btn" on:click={handleDelete} title="Delete Shape">
        🗑️
    </button>
</div>
{/if}

<style>
    .context-menu {
        position: absolute;
        display: flex;
        align-items: center;
        gap: 1rem;
        background: #ffffff;
        padding: 0.5rem 1rem;
        border-radius: 8px;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
        z-index: 1000;
        transform: translateY(-120%); /* Position above the object */
    }
    .prop {
        display: flex;
        align-items: center;
        gap: 0.5rem;
    }
    label {
        font-size: 0.9em;
        color: #333;
    }
    input[type="color"] {
        -webkit-appearance: none;
        width: 28px;
        height: 28px;
        border: none;
        background: none;
        cursor: pointer;
    }
    input[type="color"]::-webkit-color-swatch-wrapper {
        padding: 0;
    }
    input[type="color"]::-webkit-color-swatch {
        border: 1px solid #ccc;
        border-radius: 50%;
    }
    .delete-btn {
        background: transparent;
        border: none;
        font-size: 1.2rem;
        cursor: pointer;
        padding: 0.2rem;
    }
    .delete-btn:hover {
        background-color: #f0f0f0;
        border-radius: 4px;
    }
</style>
