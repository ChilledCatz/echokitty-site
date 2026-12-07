<script lang="ts">
  import { onMount } from "svelte";
    import typewriter from "./transitions/typewriter";

    let { directory = "~", command, typeSpeed = 1 } = $props();
    const typeDuration = command.length / (typeSpeed * 0.01);

    let loaded = $state(false);

    onMount(() => loaded = true);
</script>

{#if loaded}
    <span class="terminal-wrapper" aria-hidden="true">
        <span class="term-directory">{directory}</span>
        <span class="term-command" in:typewriter={{ speed: typeSpeed, delay: 500 }}>{command}</span>
        <span class="box-blinker" style="animation-duration: {typeDuration}ms;">█</span>
    </span>
{/if}

<style>
    .terminal-wrapper {
        display: block;
        gap: 1rem;
        padding: 0.5rem;
        font-size: 0.875rem;
        background-color: var(--container-color);
        box-shadow: 4px 4px var(--pure-color);
        width: fit-content;
    }

    .box-blinker {
        margin-left: -0.4rem;
        animation-name: blink;
        animation-fill-mode: forwards;
        animation-delay: 1s;
        opacity: 0%;
    }

    .term-directory {
        --arrow-break: calc(100% - 0.5rem);
        background: var(--pure-color);
        padding: 0 0.5rem 0 0.25rem;
        clip-path: polygon(0 0, var(--arrow-break) 0, 100% 50%, var(--arrow-break) 100%, 0 100%);
    }

    .term-command {
        margin: 0rem;
        margin-bottom: 0.25rem;
        color: var(--text-color);
        font-size: 0.875rem;
        text-decoration: none;
        transition: color 0.3s;
    }

    @keyframes blink {
        0% {
            opacity: 0%;
        }
        1%, 99% {
            opacity: 100%;
        }
        100% {
            opacity: 0%;
        }
    }
</style>