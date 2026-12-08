<script lang="ts">
	import type { PostInterface } from "$lib/types/types";
    import { onDestroy, onMount } from "svelte";
	import type { Attachment } from "svelte/attachments";
    import { fade, fly } from "svelte/transition";
	import Taglist from "./Taglist.svelte";
  import Link from "../Link.svelte";

    let { post }: { post: PostInterface } = $props()
</script>

<!-- <article class="container">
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
</article> -->

<article class="post-wrapper">
    <a class="post-image" href={post.path}>
        <img src={post.metadata.image} alt="thumbnail for {post.metadata.title}" />
        <div class="link-arrow">
            read post
            <img src="/images/svg/right-arrow.svg" alt="right arrow" style="width: 1.5rem" />
        </div>
    </a>
    <div class="post-details">
        <div class="title">{post.metadata.title}</div>
        <span style="opacity: 50%; text-wrap: nowrap;">@ {post.metadata.date}</span> 
        {#each post.metadata.tags as tag, index}
            <a href="/blog/category/{tag}">{tag}</a>{index+1 < post.metadata.tags.length ? ', ' : ' '}
        {/each}
        <div class="description">{post.metadata.description}</div>
    </div>
</article>

<style>
    .post-wrapper {
        position: relative;
        min-height: 256px;

        .post-image {
            position: relative;
            display: block;
            float: left;
            margin: -32px 0 -32px -16px;
            width: 256px;
            height: 256px;
            clip-path: polygon(22.5% 0, 100% 0, 77.5% 100%, 0 100%);
            shape-outside: polygon(22.5% 0, 100% 0, 77.5% 100%, 0 100%);
            shape-margin: 16px;
            z-index: 10;

            img {
                width: inherit;
                height: inherit;
                object-fit: cover;
            }

            .link-arrow {
                position: absolute;
                bottom: 0;
                right: calc((256px * 0.225) - 1rem);
                display: flex;
                align-items: center;
                gap: 0.25rem;
                background-color: var(--container-color);
                padding: 0 1rem;
                clip-path: polygon(4% 0, 100% 0, 96% 100%, 0 100%);
                color: var(--text-color);
                transition: color 150ms;
            }
        }

        .post-details {
            margin: 32px;
            height: 160px;
            padding: 1rem;
            background-color: var(--container-color);
            box-shadow: 8px 8px var(--pure-color);
                        
            .title {
                font-size: 1.5rem;
            }

            .description {
                border-top: 3px dashed var(--pure-color);
                margin-top: 8px;
                padding-top: 8px;
            }
        }
    }

    .post-wrapper:has(.post-image:hover) .link-arrow, .link-arrow:hover {
        color: var(--link-color);
    }

    .post-wrapper:nth-child(odd) {
        .post-image {
            float: right;
            margin: -32px -16px -32px 0;
        }

        .post-details {
            margin-right: 48px;
        }

    }
    
    @media only screen and (max-width: 28rem) {
        .post-wrapper .post-image .link-arrow {
            display: none;
        }

        .post-wrapper:nth-child(even) {
            .post-image {
                margin: -32px 0 -32px -128px;
            }
            .post-details {
                margin-left: 16px;
                margin-right: 8px;
            }
        }

        .post-wrapper:nth-child(odd) {
            .post-image {
                margin: -32px -128px -32px 0;
            }
            .post-details {
                margin-left: 8px;
                margin-right: 16px;
            }
        } 
    }
</style>