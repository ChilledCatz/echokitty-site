<script lang="ts">
    import type { LayoutProps } from "./$types";
    import { onNavigate } from "$app/navigation";
    import { prefersReducedMotion } from "svelte/motion";
    import { page } from "$app/state";
    import { fade, slide } from "svelte/transition";

    let { children }: LayoutProps = $props();

    const critterColors: Record<string, string> = { 
        echo: '#6d838e', glade: '#87a985' 
    };

    let critterColor = $state(critterColors[page.url.pathname.split("/furries/")[1]]);
    let critterDirection = $state(false);
    let isLeaving = $state(false);

    onNavigate((nav) => {
        critterColor = critterColors[(nav.to?.route.id)?.split('/furries/')[1] || 'echo'];
        // don't play the cool transition if:
        // 1. you don't come from, or go to, another route than the furries one
        // 2. you go to the same route for some reason
        // 3. you prefer reduced motion
        if (!nav.to?.route.id?.startsWith('/furries') || !nav.from?.route.id?.startsWith('/furries')) return;
        if (nav.to.url.pathname === nav.from?.url.pathname) return;
        if (prefersReducedMotion.current) return;

        isLeaving = true;
        return new Promise((resolve) => setTimeout(() => {
            critterDirection = !critterDirection;
            isLeaving = false;
            resolve();
        }, 500));
    });
</script>

<div 
    class="critters-wrapper {isLeaving ? 'leaving' : ''}" 
    style="
        --direction: {critterDirection ? 'row' : 'row-reverse'}; 
        --from-edge: {critterDirection ? 'right' : 'left'}
    "
    in:fade={{ delay: 500 }}
    out:fade={{ duration: 150 }}
>
    <section class="critter-info">{@render children()}</section>
    <div class="critter-panel" style="--panel-color: {critterColor}"></div>
</div>

<style>
    .critters-wrapper {
        width: 100vw;
        min-height: 100vh;
        display: flex;
        flex-direction: var(--direction);
        overflow-x: clip;
    }

    .critters-wrapper .critter-info {
        width: calc(50% - 4rem);
        padding: 2rem;
    }

    .critters-wrapper .critter-panel {
        width: 50%;
        transform-origin: var(--edge);
        animation: critter-shrink 500ms ease;
        transition: background-color 500ms ease;
        z-index: 20;
        background-color: var(--panel-color);
    }
    .critters-wrapper.leaving .critter-panel {
        animation: critter-grow 500ms ease forwards;
        transition: background-color 500ms ease;
    }

    @keyframes -global-critter-grow {
        to { transform: scaleX(3); }
    }
    @keyframes -global-critter-shrink {
        from { transform: scaleX(3); }
    }

    @media (prefers-reduced-motion: reduce) {
        .critters-wrapper .critter-panel { animation: none; }
    }

    @media only screen and (max-width: 50rem) {
        .critters-wrapper .critter-info {
            width: calc(100% - 4rem - 32px);
        }

        .critters-wrapper .critter-panel {
            width: 32px;
        }

        @keyframes -global-critter-grow {
            to { transform: scaleX(calc(100vw / 16px)); }
        }
        @keyframes -global-critter-shrink {
            from { transform: scaleX(calc(100vw / 16px)); }
        }
    }
</style>