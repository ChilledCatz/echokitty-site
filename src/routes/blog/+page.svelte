<script lang="ts">
	import Post from '$lib/components/blog/Post.svelte';
    import Link from '$lib/components/Link.svelte';
    import { setTheme } from '$lib/state.svelte.js';

    let { data } = $props();

    setTheme('woodlands')
</script>

<svelte:head>
    <title>blog</title>
</svelte:head>

<div class="title">
    <h1 class="big">blog</h1>
    <p>u want my <Link href="/rss.xml">rss feed</Link> so bad</p>
</div>

<section class="posts">
    {#each data.posts as post}
        <Post post={post} />
    {/each}
</section>

<style>
    .title {
        display: flex;
        justify-content: space-between;
        align-items: baseline;
    }

    p {
        font-style: italic;
    }

    @media only screen and (max-width: 60rem) {
        .title {
            flex-direction: column;
        }
    }

    @media only screen and (max-width: 28rem) {
        .posts {
            overflow-x: hidden;
        }
    }
</style>