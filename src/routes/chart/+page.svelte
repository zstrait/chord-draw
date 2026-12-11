<script lang="ts">
    import { onDestroy, tick, untrack } from "svelte";
    import Header from "#lib/components/Header.svelte";
    import ChartMenu from "#lib/components/Menu/ChartMenu.svelte";
    import Menu from "#lib/components/Menu/Menu.svelte";
    import ChartGrid from "#lib/components/Content/ChartGrid.svelte";
    import ChartChordPreview from "#lib/components/Content/ChartChordPreview.svelte";
    import Content from "#lib/components/Content/Content.svelte";
    import WorkspaceControls from "#lib/components/Content/WorkspaceControls.svelte";
    import Toolbar from "#lib/components/Toolbar.svelte";
    import Toast from "#lib/components/Toast.svelte";
    import ConfirmModal from "#lib/components/ConfirmModal.svelte";
    import {
        createChartChord,
        createDefaultChart,
        getChartDisplayChord,
    } from "#lib/chart.ts";
    import { resetChordStyling } from "#lib/chord.ts";
    import { isSavedChart } from "#lib/saved-data.ts";
    import { renderChartSvg } from "#lib/chart-export.ts";
    import { copyPng, copySvg, downloadPng, downloadSvg } from "#lib/export.ts";
    import type {
        ChartChord,
        Chord,
        ChordChart,
        ChartSlotPosition,
    } from "#lib/types.ts";
    import { blurInputOnEnter } from "#lib/utils.ts";
    import { handleKeybind } from "#lib/keybinds.ts";
    import { encodeChart } from "#lib/share.ts";
    import type { PageProps } from "./$types";

    let { data }: PageProps = $props();
    let chart = $state(untrack(() => $state.snapshot(data.chart)));
    const autosaveKey = "chorddraw-chart-v1";
    const historyKey = "chorddraw-chart-history-v1";
    const historyLimit = 50;
    let autosaveReady = $state(false);
    let sessionSource = $state<string | null>(null);
    let firstLoad = true;
    let past = $state<ChordChart[]>([]);
    let future = $state<ChordChart[]>([]);
    let groupedInput: HTMLInputElement | null = null;
    let menuOpen = $state(true);
    let toolbarOpen = $state(true);
    let header = $state<ReturnType<typeof Header>>();
    let toolbar = $state<ReturnType<typeof Toolbar>>();
    let selectedChordId = $state<string | null>(null);
    let isChordFocused = $state(false);
    let isMoveMode = $state(false);
    let isDuplicateMode = $state(false);
    let duplicateSource = $state<{ slot: ChartChord; width: number } | null>(
        null,
    );
    let duplicatePointer = $state<{ x: number; y: number } | null>(null);
    let isPreviewMode = $state(false);
    let chartSvg = $state("");
    let previewUrl = $state("");
    let isExporting = $state(false);
    let exportError = $state("");
    let toast = $state<ReturnType<typeof Toast>>();
    let exportRevision = $state(0);
    let renderedRevision = $state(-1);
    let rendering: Promise<void> | null = null;
    let disposed = false;
    let workspace = $state<HTMLElement>();
    let gridScroll = { left: 0, top: 0 };
    let chordPreview = $state<Partial<Chord> | null>(null);
    let chartPreview = $state<Partial<Chord> | null>(null);
    let selectedChord = $derived(findChord(selectedChordId));
    let hasChords = $derived(chart.slots.some((row) => row.some(Boolean)));
    let hasEmptySlots = $derived(
        chart.slots.some((row) => row.some((slot) => slot === null)),
    );
    let confirmModal = $state<ReturnType<typeof ConfirmModal>>();

    $effect.pre(() => {
        const initial = data.chart;
        const shared = data.hasSharedChart;
        untrack(() => {
            chart = $state.snapshot(initial);
            if (!shared) {
                try {
                    const saved = JSON.parse(
                        localStorage.getItem(autosaveKey) ?? "null",
                    );
                    if (isSavedChart(saved)) chart = saved;
                } catch {}
            }
            past = [];
            future = [];
            sessionSource = shared ? encodeChart(initial).toString() : null;
            const navigation = performance.getEntriesByType("navigation")[0] as
                PerformanceNavigationTiming | undefined;
            if (!shared || (firstLoad && navigation?.type === "reload")) {
                restoreHistory(sessionSource);
            }
            firstLoad = false;
            groupedInput = null;
            selectedChordId = null;
            isChordFocused = false;
            isMoveMode = false;
            cancelDuplicate();
            isPreviewMode = false;
            chordPreview = null;
            chartPreview = null;
            chartSvg = "";
            renderedRevision = -1;
            exportRevision++;
            exportError = "";
            gridScroll = { left: 0, top: 0 };
            autosaveReady = true;
        });
    });

    $effect(() => {
        if (!autosaveReady) return;
        const saved = JSON.stringify(chart);
        try {
            localStorage.setItem(autosaveKey, saved);
        } catch {}
        const history = JSON.stringify({
            source: sessionSource,
            chart,
            past: past.slice(-historyLimit),
            future: future.slice(-historyLimit),
        });
        try {
            sessionStorage.setItem(historyKey, history);
        } catch {
            try {
                sessionStorage.removeItem(historyKey);
            } catch {}
        }
    });

    function restoreHistory(source: string | null) {
        try {
            const saved = JSON.parse(
                sessionStorage.getItem(historyKey) ?? "null",
            );
            if (
                !saved ||
                saved.source !== source ||
                !isSavedChart(saved.chart) ||
                !Array.isArray(saved.past) ||
                !Array.isArray(saved.future)
            )
                return;

            const previous = saved.past.slice(-historyLimit);
            const next = saved.future.slice(-historyLimit);
            if (!previous.every(isSavedChart) || !next.every(isSavedChart))
                return;
            if (JSON.stringify(previous.at(-1)) === JSON.stringify(saved.chart))
                previous.pop();
            chart = saved.chart;
            past = previous;
            future = next;
        } catch {}
    }

    $effect(() => {
        if (!isPreviewMode) return;
        exportRevision;
        untrack(getChartSvg).catch(reportExportError);
    });

    $effect(() => {
        if (!isPreviewMode || !chartSvg) {
            previewUrl = "";
            return;
        }
        const url = URL.createObjectURL(
            new Blob([chartSvg], { type: "image/svg+xml" }),
        );
        previewUrl = url;
        return () => URL.revokeObjectURL(url);
    });

    onDestroy(() => {
        disposed = true;
    });

    async function getChartSvg(): Promise<string> {
        while (
            !disposed &&
            (renderedRevision !== exportRevision || !chartSvg)
        ) {
            if (rendering) {
                await rendering;
                continue;
            }
            const revision = exportRevision;
            isExporting = true;
            exportError = "";
            rendering = renderChartSvg($state.snapshot(chart))
                .then((svg) => {
                    if (!disposed && revision === exportRevision) {
                        chartSvg = svg;
                        renderedRevision = revision;
                    }
                })
                .catch((error) => {
                    if (!disposed)
                        exportError =
                            "Could not generate the chart preview. Please try again.";
                    throw error;
                })
                .finally(() => {
                    rendering = null;
                    if (!disposed) isExporting = false;
                });
            await rendering;
        }
        return disposed ? "" : chartSvg;
    }

    async function togglePreview() {
        if (!isPreviewMode) {
            if (workspace)
                gridScroll = {
                    left: workspace.scrollLeft,
                    top: workspace.scrollTop,
                };
            isMoveMode = false;
            cancelDuplicate();
            isPreviewMode = true;
            await tick();
            workspace?.scrollTo({ left: 0, top: 0, behavior: "instant" });
        } else {
            isPreviewMode = false;
            await tick();
            workspace?.scrollTo({ ...gridScroll, behavior: "instant" });
        }
    }

    function reportExportError(error: unknown) {
        console.error(error);
        toast?.show("Could not export the chart. Please try again.");
    }

    async function handleDownload(format: "SVG" | "PNG", width: number) {
        try {
            const svg = await getChartSvg();
            if (!svg) return;
            if (format === "SVG") downloadSvg(svg, "chart.svg");
            else await downloadPng(svg, width, "chart.png");
        } catch (error) {
            reportExportError(error);
        }
    }

    async function handleCopy(format: "SVG" | "PNG", width: number) {
        try {
            const svg =
                renderedRevision === exportRevision && chartSvg
                    ? chartSvg
                    : getChartSvg();
            if (format === "SVG") await copySvg(svg);
            else await copyPng(svg, width);
            toast?.show("Copied!");
        } catch (error) {
            reportExportError(error);
        }
    }

    async function handleShare() {
        try {
            const url = new URL(window.location.href);
            url.search = encodeChart(chart).toString();
            url.hash = "";
            await navigator.clipboard.writeText(url.href);
            toast?.show("Link copied!", true);
        } catch (error) {
            console.error(error);
            toast?.show("Couldn’t copy link", true);
        }
    }

    function findChord(id: string | null) {
        return chart.slots.flat().find((slot) => slot?.id === id) ?? null;
    }

    async function selectChord(id: string | null) {
        if (id === null) isChordFocused = false;
        for (const popup of document.querySelectorAll<HTMLElement>(
            "[popover]:popover-open",
        )) {
            popup.hidePopover();
        }
        if (id === selectedChordId) return;
        selectedChordId = id;
        chordPreview = null;
        await focusSelectedChord();
    }

    async function focusSelectedChord(preventScroll = true) {
        const id = selectedChordId;
        await tick();
        if (id !== null && selectedChordId === id)
            document
                .querySelector<HTMLElement>(`[data-chart-chord="${id}"]`)
                ?.focus({ preventScroll });
    }

    function focusChord(id: string) {
        isChordFocused = true;
        if (id === selectedChordId) focusSelectedChord();
        else selectChord(id);
    }

    function backToChart() {
        isChordFocused = false;
        focusSelectedChord(false);
    }

    function toggleMaximize() {
        const openBoth = !menuOpen && !toolbarOpen;
        menuOpen = openBoth;
        toolbarOpen = openBoth;
    }

    function toggleMoveMode() {
        if (isPreviewMode) return;
        cancelDuplicate();
        isMoveMode = !isMoveMode;
        if (isMoveMode) selectChord(null);
    }

    function cancelDuplicate() {
        isDuplicateMode = false;
        duplicateSource = null;
        duplicatePointer = null;
    }

    function toggleDuplicateMode() {
        if (isDuplicateMode) {
            cancelDuplicate();
        } else if (!isPreviewMode && hasChords) {
            isMoveMode = false;
            selectChord(null);
            isDuplicateMode = true;
        }
    }

    function duplicateSlot(
        position: ChartSlotPosition,
        event: MouseEvent & { currentTarget: HTMLButtonElement },
    ) {
        const { row, column } = position;
        const destination = chart.slots[row]?.[column];
        if (!isDuplicateMode || destination === undefined) return;

        if (!duplicateSource) {
            if (!destination) return;
            duplicateSource = {
                slot: $state.snapshot(destination),
                width: event.currentTarget.getBoundingClientRect().width,
            };
            if (
                event.detail > 0 &&
                !(
                    event instanceof PointerEvent &&
                    event.pointerType === "touch"
                )
            )
                duplicatePointer = { x: event.clientX, y: event.clientY };
            return;
        }

        const source = duplicateSource;
        if (destination?.id === source.slot.id) return;

        function placeCopy() {
            const current = chart.slots[row]?.[column];
            if (
                duplicateSource !== source ||
                current === undefined ||
                current?.id !== destination?.id
            )
                return;
            const copy = {
                id: crypto.randomUUID(),
                chord: $state.snapshot(source.slot.chord),
            };
            cancelDuplicate();
            setChartChord(position, copy);
        }

        if (destination) {
            event.currentTarget.focus({ preventScroll: true });
            confirmModal?.show({
                title: "Replace chord?",
                message:
                    "This slot already contains a chord. \n Replace it with the copy?",
                confirmLabel: "Replace",
                focusCancel: true,
                variant: "replace",
                onConfirm: placeCopy,
            });
        } else {
            placeCopy();
        }
    }

    function handleKeydown(event: KeyboardEvent) {
        if (event.defaultPrevented || event.isComposing) return;
        if (
            event.key === "Escape" &&
            isDuplicateMode &&
            !document.querySelector("dialog[open]")
        ) {
            event.preventDefault();
            if (!event.repeat) cancelDuplicate();
            return;
        }
        const activeChord =
            !isPreviewMode && !isMoveMode ? selectedChord : null;
        const canNavigate = !!activeChord && !isChordFocused;
        if (
            handleKeybind(event, {
                move: toggleMoveMode,
                duplicate: toggleDuplicateMode,
                preview: togglePreview,
                rotate,
                maximize: toggleMaximize,
                fill: fillEmptySlots,
                theme: () => header?.toggleTheme(),
                download: () => toolbar?.download(),
                copy: () => toolbar?.copy(),
                share: () => toolbar?.share(),
                undo,
                redo,
                clear: clearChart,
                menu: () => {
                    menuOpen = !menuOpen;
                },
                toolbar: () => {
                    toolbarOpen = !toolbarOpen;
                },
                addColumn: () => resizeChart("columns", 1),
                removeColumn: () => resizeChart("columns", -1),
                addRow: () => resizeChart("rows", 1),
                removeRow: () => resizeChart("rows", -1),
                focus: activeChord
                    ? () => focusChord(activeChord.id)
                    : undefined,
                remove: activeChord
                    ? () => removeChord(activeChord.id)
                    : undefined,
                left: canNavigate ? () => navigateChords(0, -1) : undefined,
                right: canNavigate ? () => navigateChords(0, 1) : undefined,
                up: canNavigate ? () => navigateChords(-1, 0) : undefined,
                down: canNavigate ? () => navigateChords(1, 0) : undefined,
            })
        )
            return;

        if (event.key === "Escape" && !event.isComposing && isPreviewMode) {
            event.preventDefault();
            togglePreview();
            return;
        }
        if (event.key === "Escape" && !event.isComposing && isMoveMode) {
            event.preventDefault();
            isMoveMode = false;
            return;
        }
        blurInputOnEnter(event);
        if (
            event.key !== "Enter" ||
            isPreviewMode ||
            event.defaultPrevented ||
            event.isComposing ||
            selectedChordId === null ||
            !(event.target instanceof Element) ||
            event.target.closest(
                "button, input, textarea, select, a, summary, [contenteditable], [role='button'], [role='menuitem']",
            ) ||
            document.querySelector(
                ".marker-menu, [popover]:popover-open, dialog[open]",
            )
        )
            return;

        event.preventDefault();
        selectChord(null);
    }

    function addChord(row: number, column: number) {
        if (chart.slots[row][column] !== null) return;
        setChartChord(
            { row, column },
            createChartChord($state.snapshot(chart.settings)),
        );
    }

    function setChartChord(
        { row, column }: ChartSlotPosition,
        slot: ChartChord,
    ) {
        updateChart({
            slots: chart.slots.map((entries, rowIndex) =>
                entries.map((entry, columnIndex) =>
                    rowIndex === row && columnIndex === column ? slot : entry,
                ),
            ),
        });
        selectChord(slot.id);
    }

    function fillEmptySlots() {
        if (!hasEmptySlots) return;
        const settings = $state.snapshot(chart.settings);

        updateChart({
            slots: chart.slots.map((row) =>
                row.map((slot) => slot ?? createChartChord(settings)),
            ),
        });
    }

    function resizeChart(dimension: "rows" | "columns", change: number) {
        const value = chart[dimension] + change;
        if (value >= 1) updateChart({ [dimension]: value });
    }

    async function navigateChords(rowChange: number, columnChange: number) {
        if (!selectedChord) return;
        const row = chart.slots.findIndex((entries) =>
            entries.some((slot) => slot?.id === selectedChordId),
        );
        if (row < 0) return;
        const column = chart.slots[row].findIndex(
            (slot) => slot?.id === selectedChordId,
        );
        let nextRow = row + rowChange;
        let nextColumn = column + columnChange;
        while (
            nextRow >= 0 &&
            nextRow < chart.rows &&
            nextColumn >= 0 &&
            nextColumn < chart.columns &&
            !chart.slots[nextRow]?.[nextColumn]
        ) {
            nextRow += rowChange;
            nextColumn += columnChange;
        }
        const next = chart.slots[nextRow]?.[nextColumn];
        if (!next) return;
        await selectChord(next.id);
        if (selectedChordId === next.id)
            document
                .querySelector<HTMLElement>(`[data-chart-chord="${next.id}"]`)
                ?.scrollIntoView({ block: "nearest", inline: "nearest" });
    }

    function moveChord(from: ChartSlotPosition, to: ChartSlotPosition) {
        if (
            !chart.slots[from.row]?.[from.column] ||
            chart.slots[to.row]?.[to.column] === undefined ||
            (from.row === to.row && from.column === to.column)
        )
            return;

        const slots = chart.slots.map((row) => [...row]);
        [slots[from.row][from.column], slots[to.row][to.column]] = [
            slots[to.row][to.column],
            slots[from.row][from.column],
        ];
        updateChart({ slots });
    }

    function updateChord(
        id: string,
        changes: Partial<Chord>,
        input: HTMLInputElement | null = null,
    ) {
        const slot = findChord(id);
        if (!slot) return;
        updateChart(
            {
                slots: chart.slots.map((row) =>
                    row.map((entry) =>
                        entry?.id === id
                            ? {
                                  ...entry,
                                  chord: { ...entry.chord, ...changes },
                              }
                            : entry,
                    ),
                ),
            },
            input,
        );
    }

    function removeChord(id: string) {
        updateChart({
            slots: chart.slots.map((row) =>
                row.map((slot) => (slot?.id === id ? null : slot)),
            ),
        });
    }

    function rotate() {
        if (selectedChord && !isPreviewMode) {
            updateChord(selectedChord.id, {
                rotation: (selectedChord.chord.rotation + 90) % 360,
            });
        } else {
            updateChart({
                settings: {
                    ...chart.settings,
                    rotation: (chart.settings.rotation + 90) % 360,
                },
                slots: chart.slots.map((row) =>
                    row.map((slot) =>
                        slot
                            ? {
                                  ...slot,
                                  chord: {
                                      ...slot.chord,
                                      rotation:
                                          (slot.chord.rotation + 90) % 360,
                                  },
                              }
                            : null,
                    ),
                ),
            });
        }
    }

    function resetStyling(id: string) {
        const slot = findChord(id);
        if (slot)
            updateChord(
                id,
                resetChordStyling(slot.chord, chart.settings.styling),
            );
    }

    function clearChart() {
        function clear() {
            isMoveMode = false;
            cancelDuplicate();
            selectChord(null);
            updateChart(createDefaultChart());
        }

        if (chart.slots.some((row) => row.some((slot) => slot !== null))) {
            confirmModal?.show({
                title: "Clear chart?",
                message:
                    "This will remove all chords and reset the chart settings.",
                confirmLabel: "Clear chart",
                wide: true,
                onConfirm: clear,
            });
        } else {
            clear();
        }
    }

    function remember(stack: ChordChart[]) {
        stack.push($state.snapshot(chart));
        if (stack.length > historyLimit) stack.shift();
    }

    function endInputEdit() {
        if (
            groupedInput &&
            JSON.stringify(past.at(-1)) === JSON.stringify(chart)
        ) {
            past.pop();
        }
        groupedInput = null;
    }

    function restoreChart(value: ChordChart) {
        chart = value;
        chordPreview = null;
        chartPreview = null;
        exportRevision++;
        if (selectedChordId && !findChord(selectedChordId)) selectChord(null);
    }

    function undo() {
        endInputEdit();
        const previous = past.pop();
        if (previous === undefined) return;
        remember(future);
        restoreChart(previous);
    }

    function redo() {
        endInputEdit();
        const next = future.pop();
        if (next === undefined) return;
        remember(past);
        restoreChart(next);
    }

    function updateChart(
        changes: Partial<ChordChart>,
        input: HTMLInputElement | null = null,
    ) {
        const rows = changes.rows ?? chart.rows;
        const columns = changes.columns ?? chart.columns;

        function applyChanges() {
            if (rows !== chart.rows || columns !== chart.columns) {
                changes = {
                    ...changes,
                    slots:
                        changes.slots ??
                        Array.from({ length: rows }, (_, row) =>
                            Array.from(
                                { length: columns },
                                (_, column) =>
                                    chart.slots[row]?.[column] ?? null,
                            ),
                        ),
                };
            }

            if (
                JSON.stringify(chart) ===
                JSON.stringify({ ...chart, ...changes })
            )
                return;
            if (input === null || input !== groupedInput) {
                endInputEdit();
                remember(past);
            }
            groupedInput = input;
            future = [];

            Object.assign(chart, changes);
            exportRevision++;
            if (selectedChordId && !findChord(selectedChordId))
                selectChord(null);
        }

        const removedChords = changes.slots
            ? 0
            : chart.slots.reduce(
                  (count, row, rowIndex) =>
                      count +
                      row.filter(
                          (slot, columnIndex) =>
                              slot !== null &&
                              (rowIndex >= rows || columnIndex >= columns),
                      ).length,
                  0,
              );
        if (removedChords > 0) {
            const area =
                rows < chart.rows && columns < chart.columns
                    ? "rows and columns"
                    : rows < chart.rows
                      ? chart.rows - rows === 1
                          ? "row"
                          : "rows"
                      : chart.columns - columns === 1
                        ? "column"
                        : "columns";
            confirmModal?.show({
                title: `Remove ${area}?`,
                message: `There ${removedChords === 1 ? "is a chord" : `are ${removedChords} chords`} in the ${area} you’re removing.\n${removedChords === 1 ? "This chord" : "These chords"} will be deleted.`,
                confirmLabel: `Remove ${area}`,
                onConfirm: applyChanges,
            });
        } else {
            applyChanges();
        }
    }
</script>

<svelte:head>
    <link rel="canonical" href="https://chorddraw.com/chart/" />
</svelte:head>

<svelte:window
    onfocusin={endInputEdit}
    onfocusout={endInputEdit}
    onkeydown={handleKeydown}
    onpointermove={(event) => {
        if (duplicateSource && event.pointerType !== "touch")
            duplicatePointer = { x: event.clientX, y: event.clientY };
    }}
    onclickcapture={(event) => {
        if (
            isDuplicateMode &&
            event.target instanceof Element &&
            !event.target.closest(
                "[data-chart-slot], [data-chart-duplicate], dialog",
            )
        )
            cancelDuplicate();
    }}
    onpointerdown={(event) => {
        const target = event.target;
        if (
            !isPreviewMode &&
            target instanceof Element &&
            target.closest("[data-chart-workspace]") &&
            !target.closest("[data-chart-chord], button, [popover]")
        )
            selectChord(null);
    }}
/>

{#key data.chart}
    <div class="flex h-dvh gap-4 p-2 pl-0 pb-0">
        {#if selectedChord && !isPreviewMode}
            {#key selectedChord.id}
                {@const id = selectedChord.id}
                <Menu
                    chord={selectedChord.chord}
                    chartChord
                    onChordChange={(changes, input) =>
                        updateChord(id, changes, input)}
                    onChordPreview={(changes) => {
                        if (selectedChordId === id) chordPreview = changes;
                    }}
                    onResetStyling={() => resetStyling(id)}
                    isOpen={menuOpen}
                    onToggle={() => {
                        menuOpen = !menuOpen;
                    }}
                />
            {/key}
        {:else}
            <ChartMenu
                {chart}
                onChartChange={updateChart}
                onChartPreview={(changes) => {
                    chartPreview = changes;
                }}
                isOpen={menuOpen}
                onToggle={() => {
                    menuOpen = !menuOpen;
                }}
            />
        {/if}
        <div
            class="flex min-h-0 min-w-0 flex-1 flex-col transition-[padding-bottom] duration-300 ease-in-out motion-reduce:transition-none"
            style:padding-bottom={toolbarOpen ? "0.5rem" : "0rem"}
        >
            <Header bind:this={header} />
            <div
                class="divider m-0 h-0.5 shrink-0 overflow-hidden rounded-full opacity-40 before:h-0.5 after:h-0.5"
                aria-hidden="true"
            ></div>
            {#if isChordFocused && selectedChord && !isPreviewMode}
                {@const id = selectedChord.id}
                <div
                    role="region"
                    aria-label="Focused chord"
                    tabindex="-1"
                    data-chart-chord={id}
                    class="flex min-h-0 min-w-0 flex-1 outline-none"
                >
                    <Content
                        chord={getChartDisplayChord(
                            chordPreview
                                ? { ...selectedChord.chord, ...chordPreview }
                                : selectedChord.chord,
                            chart.settings,
                        )}
                        sidebarOpen={menuOpen}
                        onChordChange={(changes, input) =>
                            updateChord(id, changes, input)}
                        onBack={backToChart}
                        isMaximized={!menuOpen && !toolbarOpen}
                        onMaximize={toggleMaximize}
                    />
                </div>
            {:else}
                <main
                    bind:this={workspace}
                    data-chart-workspace
                    aria-label="Chord chart workspace"
                    class="-mr-2 flex min-h-0 min-w-0 flex-1 justify-center-safe overflow-auto pt-5.5 pr-4 pb-2 transition-[margin-left,padding-left] duration-300 ease-in-out motion-reduce:transition-none"
                    style:margin-left={menuOpen ? "-1rem" : "-3rem"}
                    style:padding-left={menuOpen ? "1.5rem" : "3.5rem"}
                >
                    <div
                        class="flex min-h-full min-w-full shrink-0 items-center-safe"
                    >
                        <div
                            class="flex min-h-full flex-1 items-center-safe justify-center"
                        >
                            {#if isPreviewMode}
                                <div
                                    class="shrink-0 p-4"
                                    aria-busy={isExporting}
                                >
                                    {#if previewUrl}
                                        <img
                                            src={previewUrl}
                                            alt="Chart export preview"
                                            class="max-w-none rounded-xl border border-base-300 bg-white shadow-[0_4px_16px_rgb(30_45_67_/8%)]"
                                        />
                                    {:else if exportError}
                                        <p
                                            role="alert"
                                            class="text-sm text-base-content"
                                        >
                                            {exportError}
                                        </p>
                                    {:else}
                                        <p
                                            role="status"
                                            class="text-sm text-base-content/70"
                                        >
                                            Preparing preview…
                                        </p>
                                    {/if}
                                </div>
                            {:else}
                                <ChartGrid
                                    {chart}
                                    {selectedChordId}
                                    {chordPreview}
                                    {chartPreview}
                                    {isMoveMode}
                                    {isDuplicateMode}
                                    duplicateSourceId={duplicateSource?.slot.id}
                                    onDuplicateSlot={duplicateSlot}
                                    onChartChange={updateChart}
                                    onAddChord={addChord}
                                    onSelectChord={selectChord}
                                    onRemoveChord={removeChord}
                                    onFocusChord={focusChord}
                                    onChordChange={updateChord}
                                    onMoveChord={moveChord}
                                />
                            {/if}
                        </div>
                        <WorkspaceControls
                            rotation={!isPreviewMode && selectedChord
                                ? selectedChord.chord.rotation
                                : chart.settings.rotation}
                            isMaximized={!menuOpen && !toolbarOpen}
                            onMaximize={toggleMaximize}
                            onRotate={rotate}
                            rotateLabel={selectedChord && !isPreviewMode
                                ? "Rotate active chord 90 degrees clockwise"
                                : "Rotate all chords 90 degrees clockwise"}
                            showChartActions
                            onFillEmptySlots={fillEmptySlots}
                            {hasEmptySlots}
                            {isMoveMode}
                            onToggleMove={toggleMoveMode}
                            {isDuplicateMode}
                            onToggleDuplicate={toggleDuplicateMode}
                            {hasChords}
                            {isPreviewMode}
                            onTogglePreview={togglePreview}
                        />
                    </div>
                </main>
            {/if}
            <div class="relative shrink-0">
                <Toast bind:this={toast} />
                <Toolbar
                    bind:this={toolbar}
                    subject="chart"
                    columns={chart.columns}
                    isOpen={toolbarOpen}
                    onToggle={() => {
                        toolbarOpen = !toolbarOpen;
                    }}
                    onClear={clearChart}
                    onUndo={undo}
                    canUndo={past.length > 0}
                    onRedo={redo}
                    canRedo={future.length > 0}
                    svg={renderedRevision === exportRevision ? chartSvg : ""}
                    onSizeOpen={() => getChartSvg().catch(reportExportError)}
                    onCopy={handleCopy}
                    onDownload={handleDownload}
                    onShare={handleShare}
                    canDownload
                />
            </div>
        </div>
    </div>

    {#if duplicateSource && duplicatePointer}
        <ChartChordPreview
            chord={getChartDisplayChord(
                duplicateSource.slot.chord,
                chart.settings,
            )}
            x={duplicatePointer.x + 12}
            y={duplicatePointer.y + 12}
            width={duplicateSource.width}
        />
    {/if}
    <ConfirmModal bind:this={confirmModal} />
{/key}
