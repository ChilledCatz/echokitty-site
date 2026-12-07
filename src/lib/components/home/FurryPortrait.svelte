<script lang="ts">
    import { refSheetThumbnail } from "$lib/assets/echo";
    import { glade_thumbnail } from "$lib/assets/glade";
    import { fly } from "svelte/transition";
    import typewriter from "../transitions/typewriter";

    const critters = [
        { src: refSheetThumbnail, url: 'furries/echo.png', name: 'echo', alt: "my fursona, echo. she's a gay nebelung cat with nebuale for eyes" },
        { src: glade_thumbnail, url: 'furries/glade.png', name: 'glade', alt: "tba, sorry..."}
    ];

    const index: number = Math.floor(Math.random() * (critters.length));
    const critter = critters[index];

    const speed = 1;
    const typeDuration = ("icat " + critter.url).length / (speed * 0.01);
</script>

<div class="portrait-wrapper" in:fly={{ duration: 300, delay: 500, y: 8 }}>
    <span class="portrait-term">
        <span class="term-prefix">~/furries</span>
        <a 
            class="portrait-title" 
            href={critter.url.substring(0, critter.url.length - 4)} 
            in:typewriter={{ speed, delay: 1000 }}
        >
            icat {critter.url.split('/')[1]}
        </a>
        <span class="box-blinker" style="animation-duration: {typeDuration}ms;">█</span>
    </span>
    <a 
        in:fly={{ duration: 300, delay: 500 + typeDuration, y: 8 }}
        href={critter.url.substring(0, critter.url.length - 4)}
        aria-label="{critter.name}'s page"
        class="portrait-image"
    >
        <enhanced:img 
            src={critter.src} 
            alt={critter.alt}
        ></enhanced:img>
    </a>
</div>
<div style="width: 108px; height: 128px; float:right; margin: -1rem -1rem 0 0; padding: 0 0 0.5rem 0.5rem;"></div>

<style>
    .portrait-wrapper {
        position: absolute; 
        top: calc(-108px - 1.125rem); 
        right: -48px; 
        display: flex;
        flex-direction: column;
        gap: 0.5rem;
    }

    .portrait-image {
        width: 144px; 
        height: 216px; 
        object-fit: cover;
        align-self: end;
        background-color: var(--container-color);
        box-shadow: 4px 4px var(--pure-color);
        transition: all 0.3s;
        overflow: hidden;
        
        img {
            width: 144px; 
            height: 216px; 
            object-fit: cover;
            transition: all 0.3s;
        }
    }

    .portrait-term {
        gap: 1rem;
        padding: 0.5rem;
        font-size: 0.875rem;
        background-color: var(--container-color);
        box-shadow: 4px 4px var(--pure-color);
        width: 12rem;
    }

    .box-blinker {
        margin-left: -0.4rem;
        animation-name: blink;
        animation-fill-mode: forwards;
        animation-delay: 1s;
        opacity: 0%;
    }

    .term-prefix {
        --arrow-break: calc(100% - 0.5rem);
        background: var(--pure-color);
        padding: 0 0.5rem 0 0.25rem;
        clip-path: polygon(0 0, var(--arrow-break) 0, 100% 50%, var(--arrow-break) 100%, 0 100%);
    }

    .portrait-title {
        margin: 0rem;
        margin-bottom: 0.25rem;
        color: var(--text-color);
        font-size: 0.875rem;
        text-decoration: none;
        transition: color 0.3s;
    }

    .portrait-wrapper:has(.portrait-title:hover) .portrait-image, .portrait-image:hover {
        transform: translate(-4px, -8px);
        box-shadow: 8px 12px var(--link-color);

        img {
            transform: scale(1.1);
        }
    }

    .portrait-wrapper:has(.portrait-image:hover) .portrait-title, .portrait-title:hover {
        color: var(--link-color);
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