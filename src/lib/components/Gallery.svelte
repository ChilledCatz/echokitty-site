<script lang="ts">
    import GalleryItem from "./GalleryItem.svelte";
    import { backgroundState, galleryState, setGalleryState } from "../state.svelte";
	import { fade } from "svelte/transition";
	import Link from "./Link.svelte";

    let { items } = $props()
</script>


<div class="thumbnailGrid">
    {#each items as item}
        <GalleryItem src={item.src} thumbnail={item.thumbnail} alt={item.alt} description={item.description} />
    {/each}
</div>
{#if galleryState.src && galleryState.description}
    <div 
        transition:fade={{ duration: 150 }}
        class="gallery" 
        role="none" 
        onkeydown={() => { /* edit this pleeaaase */ }} 
        onclick={() => {setGalleryState(null, null, null)}}
    >
        <enhanced:img class="galleryFull" src={galleryState.src} alt={galleryState.alt} />
        <div class="description">
            { galleryState.description.text && `${galleryState.description.text} |` } done by: <Link href={galleryState.description.href} target="_blank">{galleryState.description.artist}</Link>
        </div>
    </div>
{/if}

<style>
    .thumbnailGrid {
        display: grid;
        grid-template-columns: repeat(6, minmax(100px, 1fr));
        margin-right: 24px;
    }

    .gallery {
        width: 100vw;
        height: 100vh;
        position: fixed;
        inset: 0;
        z-index: 99;
        background-color: rgba(0, 0, 0, 0.75);
        display: flex;
        flex-direction: column;
        gap: 24px;
        justify-content: center;
        align-items: center;
    }

    .galleryFull {
        max-width: 80vw;
        height: auto;
        max-height: 80vh;
        object-fit: contain;
    }

    .description {
        text-align: center;
        background-color: var(--container-color);
        padding: 12px;
        border: solid 2px;
        overflow: hidden;
        text-overflow: ellipsis;
        width: 75%;
    }

    @media only screen and (max-width: 60rem) {
        .thumbnailGrid {
            grid-template-columns: repeat(3, minmax(100px, 1fr));
        }
    }
</style>
