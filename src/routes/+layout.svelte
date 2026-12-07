<script lang="ts">
    import { onNavigate } from "$app/navigation";
    import Sidebar from "$lib/components/Sidebar.svelte";
    import { fade, fly } from "svelte/transition";
    import type { LayoutProps } from "./$types";
  import { onMount } from "svelte";

    let { children, data }: LayoutProps = $props();

    let transition = $state('');
    let mounted = $state(false);

    onNavigate((nav) => {
        if (!nav.to?.url.pathname.includes('furries')) {
            transition = nav.to?.url.pathname || '';
        }
    })

    onMount(() => mounted = true);
</script>

<Sidebar />

<!-- @todo: add reduced motion -->
{#if mounted}
    {#key transition}
        <div 
            class="wrapper" 
            in:fly|global={{ duration: 300, delay: 150, y: 25 }} 
            out:fade|global={{ duration: 150 }}
        >
            {@render children()}
        </div>
    {/key}
{/if}

<style>
    .wrapper {
        z-index: 0;
        transition: all 0.3s;
        overflow-x: visible;
    }
</style>
