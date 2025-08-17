<script lang="ts">
    import { onMount, createEventDispatcher, onDestroy } from 'svelte';
    import { fabric } from 'fabric';
    import Toolbar from './Toolbar.svelte';
    import ContextMenu from './ContextMenu.svelte';

    export let imageUrl: string;
    const dispatch = createEventDispatcher<{ reset: void }>();

    let canvasEl: HTMLCanvasElement;
    let canvasContainer: HTMLDivElement;
    let canvas: fabric.Canvas;

    // --- State ---
    let activeTool = 'select';
    let isDrawing = false;
    let startX = 0, startY = 0;
    let currentShape: fabric.Object | null = null;
    let selectedObject: fabric.Object | null = null;
    let menuTop = 0;
    let menuLeft = 0;

    // --- Lifecycle ---
    onMount(() => {
        canvas = new fabric.Canvas(canvasEl, { preserveObjectStacking: true });
        loadBackgroundImage();

        canvas.on('mouse:down', handleMouseDown);
        canvas.on('mouse:move', handleMouseMove);
        canvas.on('mouse:up', handleMouseUp);
        canvas.on('selection:created', handleSelection);
        canvas.on('selection:updated', handleSelection);
        canvas.on('selection:cleared', handleSelectionCleared);

        return () => canvas.dispose();
    });

    $: if (canvas && imageUrl) loadBackgroundImage();
    $: if (canvas) updateCanvasForTool(activeTool);

    // --- Core Functions ---
    function loadBackgroundImage() {
        fabric.Image.fromURL(imageUrl, (img) => {
            if (!img.width || !img.height) return;
            const containerWidth = canvasContainer.clientWidth;
            const containerHeight = window.innerHeight * 0.8;
            const scale = Math.min(containerWidth / img.width, containerHeight / img.height, 1);
            canvas.setWidth(img.width * scale);
            canvas.setHeight(img.height * scale);
            canvas.setBackgroundImage(img, canvas.renderAll.bind(canvas), {
                scaleX: canvas.width / img.width,
                scaleY: canvas.height / img.height,
            });
        }, { crossOrigin: 'anonymous' });
    }

    function updateCanvasForTool(tool: string) {
        canvas.selection = tool === 'select';
        canvas.defaultCursor = tool === 'select' ? 'default' : 'crosshair';
        canvas.getObjects().forEach(obj => obj.set({ selectable: tool === 'select' }));
    }

    // --- Event Handlers ---
    function handleMouseDown(opt: fabric.IEvent<MouseEvent>) {
        if (activeTool === 'select' || !opt.e) return;
        isDrawing = true;
        const pointer = canvas.getPointer(opt.e);
        startX = pointer.x; startY = pointer.y;
        switch (activeTool) {
            case 'rectangle': currentShape = new fabric.Rect({ left: startX, top: startY, width: 0, height: 0, fill: 'transparent', stroke: '#ff0000', strokeWidth: 3 }); break;
            case 'arrow': currentShape = new fabric.Line([startX, startY, startX, startY], { stroke: '#ff0000', strokeWidth: 3 }); break;
            case 'text':
                const text = new fabric.IText('Type something...', { left: startX, top: startY, fill: '#ff0000', fontSize: 24 });
                canvas.add(text);
                canvas.setActiveObject(text);
                text.enterEditing();
                isDrawing = false; activeTool = 'select'; return;
        }
        canvas.add(currentShape);
    }

    function handleMouseMove(opt: fabric.IEvent<MouseEvent>) {
        if (!isDrawing || !currentShape || !opt.e) return;
        const pointer = canvas.getPointer(opt.e);
        if (currentShape instanceof fabric.Rect) currentShape.set({ left: Math.min(startX, pointer.x), top: Math.min(startY, pointer.y), width: Math.abs(startX - pointer.x), height: Math.abs(startY - pointer.y) });
        else if (currentShape instanceof fabric.Line) currentShape.set({ x2: pointer.x, y2: pointer.y });
        canvas.renderAll();
    }

    function handleMouseUp(opt: fabric.IEvent<MouseEvent>) {
        if (!isDrawing || !currentShape) return;
        if (activeTool === 'arrow' && currentShape instanceof fabric.Line) {
            createArrow(currentShape);
            canvas.remove(currentShape);
        }
        isDrawing = false; currentShape = null;
        if (activeTool !== 'select') activeTool = 'select';
    }

    function handleSelection(e: fabric.IEvent) {
        selectedObject = canvas.getActiveObject();
        if (!selectedObject || !canvas.viewportTransform) return;
        const { tl } = selectedObject.aCoords;
        menuLeft = tl.x * canvas.getZoom() + canvas.viewportTransform[4];
        menuTop = tl.y * canvas.getZoom() + canvas.viewportTransform[5];
    }

    function handleSelectionCleared(e: fabric.IEvent) { selectedObject = null; }
    function handleObjectPropertyChange(e: CustomEvent<{ property: string; value: any }>) { if(selectedObject) selectedObject.set(e.detail.property, e.detail.value); canvas.renderAll(); }
    function handleObjectDelete() { if (selectedObject) { canvas.remove(selectedObject); canvas.discardActiveObject().renderAll(); selectedObject = null; } }
    function createArrow(line: fabric.Line) { const [x1, y1, x2, y2] = [line.x1, line.y1, line.x2, line.y2]; const angle = Math.atan2(y2 - y1, x2 - x1); const arrowhead = new fabric.Triangle({ width: 15, height: 15, left: x2, top: y2, originX: 'center', originY: 'center', angle: angle * (180 / Math.PI) + 90, fill: line.stroke }); canvas.add(new fabric.Group([line, arrowhead])); }

    // --- Export Functions ---
    function handleDownload() {
        const dataURL = canvas.toDataURL({ format: 'png', quality: 1.0 });
        const link = document.createElement('a');
        link.href = dataURL;
        link.download = `edited-image-${Date.now()}.png`;
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
    }

    async function handleCopy() {
        try {
            canvas.toBlob(async (blob) => {
                if (!blob) { alert("Couldn't create image blob."); return; }
                await navigator.clipboard.write([new ClipboardItem({ 'image/png': blob })]);
                alert('Image copied to clipboard!');
            }, 'image/png');
        } catch (err) {
            console.error('Failed to copy image:', err);
            alert('Error: Could not copy image to clipboard.');
        }
    }
</script>

<div class="editor-wrapper">
    <Toolbar bind:value={activeTool} on:reset={() => dispatch('reset')} on:copy={handleCopy} on:download={handleDownload} />
    {#if selectedObject}
        <ContextMenu targetObject={selectedObject} {top} {left} on:change={handleObjectPropertyChange} on:delete={handleObjectDelete} />
    {/if}
    <div class="canvas-container" bind:this={canvasContainer}>
        <canvas bind:this={canvasEl}></canvas>
    </div>
</div>

<style>
    .editor-wrapper { display: flex; flex-direction: column; width: 100%; height: 100%; gap: 1rem; }
    .canvas-container { flex-grow: 1; display: flex; justify-content: center; align-items: center; overflow: auto; padding: 1rem; background-color: #f0f0f0; border-radius: 8px; position: relative; }
    canvas { border: 1px solid #ccc; border-radius: 4px; }
</style>
