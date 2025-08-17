<script lang="ts">
    import { createEventDispatcher } from 'svelte';

    export let value: string; // Formerly selectedTool, now a bindable prop

    const dispatch = createEventDispatcher<{ reset: void, copy: void, download: void }>();

    function selectTool(tool: string) {
        value = tool; // This will update the parent's bound variable
    }
</script>

<div class="toolbar">
    <div class="tool-group">
        <button class:active={value === 'select'} on:click={() => selectTool('select')} title="Select & Move">✋</button>
        <button class:active={value === 'rectangle'} on:click={() => selectTool('rectangle')} title="Rectangle">▭</button>
        <button class:active={value === 'arrow'} on:click={() => selectTool('arrow')} title="Arrow">→</button>
        <button class:active={value === 'text'} on:click={() => selectTool('text')} title="Text">T</button>
    </div>
    <div class="action-group">
        <button on:click={() => dispatch('copy')} title="Copy to Clipboard">📋 Copy</button>
        <button on:click={() => dispatch('download')} title="Download as PNG">💾 Download</button>
        <button class="reset-button" on:click={() => dispatch('reset')} title="Load New Image">🔄 Reset</button>
    </div>
</div>

<style>
    .toolbar {
        display: flex;
        justify-content: space-between;
        align-items: center;
        background-color: #ffffff;
        padding: 0.5rem 1rem;
        border-radius: 8px;
        box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        border: 1px solid #e0e0e0;
    }
    .tool-group, .action-group {
        display: flex;
        gap: 0.5rem;
    }
    button {
        padding: 0.5rem 0.8rem;
        font-size: 1.2rem;
        border: 1px solid transparent;
        background-color: transparent;
        border-radius: 6px;
        cursor: pointer;
        transition: background-color 0.2s, border-color 0.2s;
    }
    button:hover {
        background-color: #f0f0f0;
        border-color: #ccc;
    }
    button.active {
        background-color: #e0e7ff;
        border-color: #007bff;
    }
    .reset-button {
        background-color: #f8d7da;
        border-color: #f5c6cb;
    }
    .reset-button:hover {
        background-color: #f1b0b7;
    }
</style>
