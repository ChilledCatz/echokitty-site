<script lang="ts">
	import { setGalleryState } from ".././state.svelte";

	let { src, thumbnail, alt, description } = $props();
</script>

<!-- svelte-ignore a11y_no_static_element_interactions -->
<!-- svelte-ignore a11y_click_events_have_key_events -->
<div 
	class="galleryImage"
	onclick={() => {
		setGalleryState(src, alt, description);
	}}
>
	<enhanced:img class="thumbnail" src={thumbnail} {alt} />
</div>

<style>
	.galleryImage {
		position: relative;
		width: 144px;
		height: 144px;
		margin: 8px -8px;
		transition: all 0.3s;
		clip-path: polygon(22.5% 0, 100% 0, 77.5% 100%, 0 100%);
		z-index: 1;
		animation: slide-in 300ms ease backwards;
		animation-delay: var(--delay);
	}

	.thumbnail {
		width: 100%;
		height: 100%;
		z-index: 1;
		cursor: pointer;
		transition: all 450ms;
		object-fit: cover;
		object-position: 50% 20%;
	}

	.thumbnail:hover {
		transition: transform 125ms;
		transform: scale(1.1);
		clip-path: polygon(22.5% 0, 100% 0, 77.5% 100%, 0 100%);
	}

	.galleryImage:hover {
		transition: transform 125ms;
		transform: translate(-4px, -8px);
	}

	
    @keyframes slide-in { 
        from { opacity: 0; transform: translate(-4px, -8px); } 
    }

    @media (prefers-reduced-motion: reduce) { 
        .galleryImage { animation: none; } 
    }
</style>
