<script lang="ts">
  import type { LayoutProps } from "./$types";

    let { children }: LayoutProps = $props();
</script>

<div class="blog-wrapper">
    {@render children()}
</div>

<style>
    .blog-wrapper {
        width: 62.5vw;
        margin: 32px auto 5rem;
    }
    
    @media only screen and (max-width: 60rem) {
        .blog-wrapper {
            width: calc(100vw - 32px);
        }
    }
</style>