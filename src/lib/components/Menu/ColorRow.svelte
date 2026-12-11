<script lang="ts">
    import { Plus } from "@lucide/svelte";

    type Props = {
        label: string;
        value: string;
        onselect: (color: string) => void;
        oncustom: (anchor: HTMLElement) => void;
    };

    let { label, value, onselect, oncustom }: Props = $props();
    let colorAnchor = $state<HTMLDivElement>();

    type Color = {
        name: string;
        hex: string;
    };

    const colorPresets: Color[] = [
        {
            name: "Black",
            hex: "#000000",
        },
        {
            name: "White",
            hex: "#FFFFFF",
        },
        {
            name: "Blue",
            hex: "#5A9ED6",
        },
        {
            name: "Red",
            hex: "#CD3E44",
        },
    ];

    let customSelected = $derived(
        value !== "transparent" &&
            !colorPresets.some((preset) => preset.hex === value),
    );
</script>

<div class="flex justify-between items-center">
    <span class="text-sm">{label}</span>
    <div class="flex gap-2">
        {#if label === "Background"}
            <button
                class="btn btn-circle size-5 ring-primary ring-offset-1 transparent-swatch"
                class:ring-2={value === "transparent"}
                value="transparent"
                onclick={() => onselect("transparent")}
                aria-label="Transparent background"
            >
            </button>
        {/if}

        {#each colorPresets as preset}
            <button
                class="btn btn-circle size-5 ring-primary ring-offset-1"
                class:ring-2={value === preset.hex}
                style:background-color={preset.hex}
                aria-label={preset.name}
                value={preset.hex}
                onclick={() => onselect(preset.hex)}
            ></button>
        {/each}
        <div class="flex" bind:this={colorAnchor}>
            <button
                class="btn btn-circle size-5"
                class:ring-2={customSelected}
                style:background-color={customSelected ? value : undefined}
                onclick={() => {
                    if (colorAnchor) oncustom(colorAnchor);
                }}
            >
                {#if !customSelected}
                    <Plus size={14} />
                {/if}
            </button>
        </div>
    </div>
</div>

<style>
    .transparent-swatch {
        background-image: repeating-conic-gradient(
            #cbd7e6 0% 25%,
            white 0% 50%
        );
        background-size: 8px 8px;
    }
</style>
