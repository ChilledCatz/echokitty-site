<script lang="ts">
    import GalleryItem from "./GalleryItem.svelte";
    import { backgroundState, galleryState, setGalleryState } from "../state.svelte";
	import { fade } from "svelte/transition";
	import Link from "./Link.svelte";

    let { items, animationDelay = 0 } = $props()
</script>


<div class="thumbnailGrid">
    {#each items as item, index}
        <div class="galleryItem" style="--delay: {animationDelay + (index * 50)}ms;">
            <GalleryItem src={item.src} thumbnail={item.thumbnail} alt={item.alt} description={item.description} />
            <div class="galleryShadow"></div>
        </div>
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
        display: flex;
        flex-wrap: wrap;
        margin-right: 24px;

        .galleryItem {
            position: relative;
        }
        
        .galleryShadow {
            position: absolute;
            top: 8px;
            left: -8px;
            width: 144px;
            height: 144px;
            clip-path: polygon(22.5% 0, 100% 0, 77.5% 100%, 0 100%);
            z-index: 0;
            background-color: var(--container-color);
            transition: all 450ms;
        }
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
    }

    .galleryItem:hover .galleryShadow {
        transition: all 150ms;
        background-color: var(--pure-color);
    }

    @media only screen and (max-width: 60rem) {
        .thumbnailGrid {
            grid-template-columns: repeat(3, minmax(100px, 1fr));
        }
    }
</style>
