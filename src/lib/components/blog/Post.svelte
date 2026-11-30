<script lang="ts">
	import type { PostInterface } from "$lib/types/types";
    import { onDestroy, onMount } from "svelte";
	import type { Attachment } from "svelte/attachments";
    import { fade, fly } from "svelte/transition";
	import Taglist from "./Taglist.svelte";

    let { post }: { post: PostInterface } = $props()
</script>

<article class="container">
    <div class="thumbnail-grid">
        <a class="thumbnail" href={post.path} title="link to post">
            <img class="thumbnail-image" src={post.metadata.image} alt="thumbnail image for {post.metadata.title}" />
        </a>
    </div>

    <div 
        in:fly={{ duration: 300, delay: 150, y: 25 }} 
        out:fade={{ duration: 150 }} 
    >
        <div class="title">{post.metadata.title} <span style="opacity: 50%; text-wrap: nowrap;">@ {post.metadata.date}</span> </div>
        <div class="description">{post.metadata.description}</div>
        <Taglist tags={post.metadata.tags} />
    </div>
</article>

<style>
    .container {
        display: grid;
        gap: 1rem;
        grid-template-columns: repeat(2, 1fr);
        background-color: var(--container-color);
        border-bottom: 3px dotted var(--header-color);
        text-decoration: none;
        color: unset;
        width: 100%;
        overflow: hidden;
        padding-bottom: 1rem;
        margin-bottom: 1rem;
    }

    .container:last-child {
        padding-bottom: 0;
        margin-bottom: 0;
        border-bottom: none;
    }

    .thumbnail {
        position: relative;
        float: left;
        width: 100%;
        height: 12rem;
    }

    .thumbnail-shadow {
        position: absolute;
        z-index: -10;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: var(--pure-color);
    }

    .thumbnail-image {
        object-fit: cover;
        mask: inherit;
        width: 100%;
        height: 100%;
        transition: all 0.3s;
    }

    .title {
        font-weight: bolder;
        margin-bottom: 4px;
    }

    .description {
        opacity: 75%;
        height: 100%;
        font-style: italic;
        text-overflow: ellipsis;
        overflow: hidden;
        padding-left: 2%;
    }
</style>