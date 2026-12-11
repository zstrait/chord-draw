<script lang="ts">
    import { RotateCcw } from "@lucide/svelte";
    import type { Chord } from "#lib/types.ts";
    import { resetChordStyling } from "#lib/chord.ts";
    import Dropdown from "../Dropdown.svelte";
    import ColorRow from "./ColorRow.svelte";
    import ColorPicker from "../ColorPicker.svelte";
    import NumberInput from "./NumberInput.svelte";

    type Props = {
        chord: Chord;
        title?: string;
        titleClass?: string;
        compact?: boolean;
        onChordChange: (
            changes: Partial<Chord>,
            input?: HTMLInputElement,
        ) => void;
        onChordPreview?: (changes: Partial<Chord> | null) => void;
        onResetStyling?: () => void;
    };

    type ColorField =
        "chordColor" | "lineColor" | "noteColor" | "backgroundColor";

    let {
        chord,
        onChordChange,
        onChordPreview,
        onResetStyling,
        title = "Customize",
        titleClass = "text-base",
        compact = false,
    }: Props = $props();
    let colorFields = $state<Partial<Record<ColorField, HTMLFieldSetElement>>>(
        {},
    );
    let picker = $state<{ field: ColorField; anchor: HTMLElement } | null>(
        null,
    );
    let customColors = $state<Partial<Record<ColorField, string>>>({});
    let hasMarkerColors = $derived(
        [...chord.strings, ...chord.barres].some(
            (marker) => marker.color !== undefined,
        ),
    );

    const colorLabels: Record<ColorField, string> = {
        chordColor: "Chord Color",
        noteColor: "Note Color",
        lineColor: "Line Color",
        backgroundColor: "Background",
    };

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
        {
            name: "Green",
            hex: "#8AAE6E",
        },
    ];

    function getColorOptions(field: ColorField) {
        const options = [
            ...colorPresets.map((color) => ({
                label: color.name,
                value: color.hex,
                color: color.hex,
                reselect:
                    hasMarkerColors &&
                    (field === "noteColor" || field === "chordColor"),
            })),
            {
                label: "Custom...",
                selectedLabel: "Custom",
                value: "custom",
                color:
                    customColors[field] ??
                    (getColorValue(chord.styling[field]) === "custom"
                        ? chord.styling[field]
                        : undefined),
                reselect: true,
            },
        ];

        return field === "backgroundColor"
            ? [
                  {
                      label: "Transparent",
                      value: "transparent",
                      color: "transparent",
                  },
                  ...options,
              ]
            : options;
    }

    function getColorValue(value: string) {
        return value === "transparent" ||
            colorPresets.some((color) => color.hex === value)
            ? value
            : "custom";
    }

    function colorChanges(field: ColorField, value: string): Partial<Chord> {
        const styling = { ...chord.styling, [field]: value };
        if (field === "chordColor") {
            styling.lineColor = value;
            styling.noteColor = value;
        }
        const changes: Partial<Chord> = { styling };
        if (field === "noteColor" || field === "chordColor") {
            changes.strings = chord.strings.map((note) => ({
                ...note,
                color: undefined,
            }));
            changes.barres = chord.barres.map((barre) => ({
                ...barre,
                color: undefined,
            }));
        }
        return changes;
    }

    function changeColor(field: ColorField, value: string) {
        if (value === "custom") {
            const anchor = colorFields[field];
            if (anchor) picker = { field, anchor };
            return;
        }

        onChordChange(colorChanges(field, value));
    }

    function applyCustomColor(value: string) {
        if (!picker) return;
        const field = picker.field;
        customColors[field] = value;
        if (field === "chordColor") {
            customColors.lineColor = value;
            customColors.noteColor = value;
        }
        changeColor(field, value);
    }
</script>

<div>
    <div class="flex justify-between items-center pb-2">
        <span class={`${titleClass} font-semibold text-primary`}>{title}</span>
        <div
            class="reset-tooltip tooltip tooltip-left"
            data-tip="Reset styling"
        >
            <button
                type="button"
                class="flex size-9 shrink-0 cursor-pointer items-center justify-center rounded-full border-0 bg-transparent p-0 text-primary hover:bg-primary/10 focus-visible:outline-2 focus-visible:outline-offset-2"
                aria-label="Reset customization"
                onclick={() => {
                    if (onResetStyling) onResetStyling();
                    else onChordChange(resetChordStyling(chord));
                }}
            >
                <RotateCcw size={22} color="currentColor" />
            </button>
        </div>
    </div>
    <div>
        <div class={["flex flex-col", compact ? "gap-5" : "gap-6"]}>
            <div class="tabs tabs-box tabs-sm bg-base-200/90 p-1.5">
                <input
                    type="radio"
                    class="tab flex-1 h-8.25 border-[0.5px] border-transparent checked:border-base-300/60"
                    name="chord-style"
                    aria-label="Normal"
                    checked={chord.styling.style === "normal"}
                    onchange={() => {
                        onChordChange({
                            styling: {
                                ...chord.styling,
                                style: "normal",
                            },
                        });
                    }}
                />
                <input
                    type="radio"
                    class="tab flex-1 h-8.25 border-[0.5px] border-transparent checked:border-base-300/60"
                    name="chord-style"
                    aria-label="Handdrawn"
                    checked={chord.styling.style === "handdrawn"}
                    onchange={() => {
                        onChordChange({
                            styling: {
                                ...chord.styling,
                                style: "handdrawn",
                            },
                        });
                    }}
                />
            </div>

            <div class={["flex flex-col", compact ? "gap-3.5" : "gap-4"]}>
                {#each Object.entries(colorLabels) as [field, label]}
                    <ColorRow
                        {label}
                        value={chord.styling[field as ColorField]}
                        onselect={(color) =>
                            changeColor(field as ColorField, color)}
                        oncustom={(anchor) => {
                            picker = { field: field as ColorField, anchor };
                        }}
                    />
                {/each}
            </div>
        </div>

        <div class={["grid grid-cols-2 gap-4", compact ? "pt-4" : "pt-5"]}>
            <fieldset class="fieldset">
                <legend class="fieldset-legend">Note Size</legend>
                <NumberInput
                    label="Note Size"
                    value={chord.styling.noteSize}
                    max={40}
                    onchange={(value, input) =>
                        onChordChange(
                            {
                                styling: {
                                    ...chord.styling,
                                    noteSize: value,
                                },
                            },
                            input,
                        )}
                />
            </fieldset>

            <fieldset class="fieldset">
                <legend class="fieldset-legend">Line Thickness</legend>
                <NumberInput
                    label="Line Thickness"
                    value={chord.styling.lineThickness}
                    max={10}
                    onchange={(value, input) =>
                        onChordChange(
                            {
                                styling: {
                                    ...chord.styling,
                                    lineThickness: value,
                                },
                            },
                            input,
                        )}
                />
            </fieldset>
        </div>
    </div>

    <div class="grid grid-cols-2 gap-4">
        <fieldset class="fieldset">
            <legend class="fieldset-legend">Title Font Size</legend>
            <NumberInput
                label="Title Font Size"
                value={chord.styling.titleFontSize}
                max={72}
                onchange={(value, input) =>
                    onChordChange(
                        {
                            styling: { ...chord.styling, titleFontSize: value },
                        },
                        input,
                    )}
            />
        </fieldset>

        <fieldset class="fieldset">
            <legend class="fieldset-legend">Note Font Size</legend>
            <NumberInput
                label="Note Font Size"
                value={chord.styling.fingerFontSize}
                max={48}
                onchange={(value, input) =>
                    onChordChange(
                        {
                            styling: {
                                ...chord.styling,
                                fingerFontSize: value,
                            },
                        },
                        input,
                    )}
            />
        </fieldset>
    </div>
</div>

{#if picker}
    {#key picker.field}
        <ColorPicker
            label={colorLabels[picker.field]}
            value={customColors[picker.field] ??
                (chord.styling[picker.field] === "transparent"
                    ? "#FFFFFF"
                    : chord.styling[picker.field])}
            anchor={picker.anchor}
            onApply={applyCustomColor}
            onPreview={(value) =>
                onChordPreview?.(
                    value !== null && picker
                        ? colorChanges(picker.field, value)
                        : null,
                )}
            onClose={() => {
                picker = null;
            }}
        />
    {/key}
{/if}

<style>
    .reset-tooltip[data-tip]::before {
        font-size: 0.8125rem;
    }
</style>
