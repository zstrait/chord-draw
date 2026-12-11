<script lang="ts">
    import { tick } from "svelte";
    import { CircleAlert } from "@lucide/svelte";

    let dialog: HTMLDialogElement;
    const id = $props.id();
    let content = $state({
        title: "",
        message: "",
        confirmLabel: "Continue",
        wide: false,
        variant: undefined as "replace" | undefined,
    });
    let replace = $derived(content.variant === "replace");
    let cancelButton: HTMLButtonElement;
    let confirmButton: HTMLButtonElement;
    let confirmAction: (() => void) | undefined;

    export async function show({
        onConfirm,
        focusCancel = false,
        wide = false,
        variant,
        ...options
    }: {
        title: string;
        message: string;
        confirmLabel: string;
        focusCancel?: boolean;
        wide?: boolean;
        variant?: "replace";
        onConfirm: () => void;
    }) {
        for (const popup of document.querySelectorAll<HTMLElement>(
            "[popover]:popover-open",
        )) {
            popup.hidePopover();
        }
        content = { ...options, wide, variant };
        confirmAction = onConfirm;
        await tick();
        dialog.returnValue = "";
        dialog.showModal();
        const initialButton = focusCancel ? cancelButton : confirmButton;
        initialButton.focus();
    }

    function confirm() {
        const action = confirmAction;
        confirmAction = undefined;
        action?.();
        dialog.close("confirm");
    }
</script>

<dialog
    bind:this={dialog}
    class="modal"
    aria-labelledby={`${id}-title`}
    aria-describedby={`${id}-message`}
    onkeydown={(event) => {
        if (event.key !== "Enter" || event.isComposing) return;
        event.preventDefault();
        event.stopPropagation();
        if (!event.repeat) confirm();
    }}
    onclose={() => {
        if (!dialog.open) confirmAction = undefined;
    }}
>
    <div
        class={`modal-box ${replace ? "max-w-[24rem]" : content.wide ? "max-w-[30rem]" : "max-w-[27rem]"} overflow-hidden rounded-2xl bg-base-100 p-0 text-base-content shadow-2xl`}
    >
        <div
            class="flex items-center gap-2.5 bg-(--toolbar-bg) px-5 py-4 text-neutral-content"
        >
            <CircleAlert
                size={24}
                strokeWidth={2.5}
                class="shrink-0"
                aria-hidden="true"
            />
            <h2 id={`${id}-title`} class="text-xl font-semibold">
                {content.title}
            </h2>
        </div>
        <div class="p-5 pt-4">
            <p
                id={`${id}-message`}
                class="whitespace-pre-line text-base leading-relaxed"
            >
                {content.message}
            </p>
            <form
                method="dialog"
                class="modal-action mt-5 gap-3"
                class:flex-wrap={replace}
            >
                <button
                    bind:this={cancelButton}
                    class="btn btn-outline min-w-24 rounded-lg px-5 text-sm font-medium shadow-none hover:bg-primary/10 hover:text-base-content"
                    value="cancel">Cancel</button
                >
                <button
                    bind:this={confirmButton}
                    type="button"
                    class="btn btn-primary min-w-28 rounded-lg px-5 text-sm font-semibold shadow-sm"
                    onclick={confirm}>{content.confirmLabel}</button
                >
            </form>
        </div>
    </div>
    <form method="dialog" class="modal-backdrop">
        <button value="cancel" aria-label="Cancel">Cancel</button>
    </form>
</dialog>

<style>
    :global([data-theme="dark"]) .modal-box {
        --toolbar-bg: #34465e;
        --color-base-100: #c4cedb;
        --color-base-300: #8597af;
        --color-base-content: #1e2d43;
        --color-primary: #456a98;
        --color-primary-content: #f1f5fa;
    }
</style>
