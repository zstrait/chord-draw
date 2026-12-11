<script lang="ts">
    import type { Chord } from "#lib/types.ts";
    import ChordEditor from "./ChordEditor.svelte";

    let {
        chord,
        x,
        y,
        width,
    }: { chord: Chord; x: number; y: number; width: number } = $props();
</script>

<div
    class="chord-preview pointer-events-none fixed left-0 top-0 z-50 rounded-xl opacity-90 shadow-xl ring-2 ring-primary"
    style:width={`${width}px`}
    style:transform={`translate(${x}px, ${y}px)`}
    aria-hidden="true"
    inert
>
    <ChordEditor
        {chord}
        rotation={chord.rotation}
        active={false}
        onChordChange={() => {}}
    />
</div>

<style>
    :global(body:has(dialog[open])) .chord-preview {
        visibility: hidden;
    }
</style>
