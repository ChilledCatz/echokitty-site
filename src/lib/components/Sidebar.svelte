<script lang="ts">
    import { clickOutside } from "./events/clickOutside";
    import { page } from "$app/state";
  import { fly } from "svelte/transition";

    const links = [
        { href: "/home", title: "home", icon: '/images/svg/home.svg' },
        // { href: "/things", title: "stuff" },
        { href: "/blog", title: "blog", icon: '/images/svg/article.svg' },
        { href: "/furries", title: "furries", icon: '/images/svg/paw.svg', children: [
            { href: "/furries/echo", title: "echo" },
            { href: "/furries/glade", title: "glade" }
        ] }
    ]

    const isCurrent = (href: string) => page.url.pathname.includes(href);
    const currentStyle = "background-color: var(--link-color);"

    let openDropdown: string|null = $state(null);
</script>

<div class="background-invert"></div>
<div class="bar-invert"></div>
<nav class="sidebar" style="grid-template-columns: repeat({links.length}, 1fr);">
    {#each links as link}
        {#if (!link.children)}
            <div class="link">
                <a 
                    href={link.href} 
                    aria-current={isCurrent(link.href)}
                    style={isCurrent(link.href) ? currentStyle : ""}
                >    
                    {link.title}
                </a>
            </div>
        {:else}
            <div class="dropdown link">
                <button
                    use:clickOutside
                    onoutsideclick={ () => {openDropdown = null} } 
                    class="link"
                    onclick={() => {
                        if (openDropdown) {
                            openDropdown = null;
                        } else openDropdown = link.title;
                    }}
                    tabindex={0}
                >
                    <span class="dropdown-text">{link.title}</span>
                </button>
                {#if (openDropdown === link.title)}
                    <div class="dropdown-options">
                        {#each link.children as child}
                            <a 
                                class="dropdown-option" 
                                href={child.href}
                                style={isCurrent(child.href) ? currentStyle : ""}
                            >
                                {child.title}
                            </a>
                        {/each}
                    </div>
                {/if}
            </div>
        {/if}
    {/each}
</nav>

<style>
    .background-invert,
    .bar-invert,
    .sidebar {
        position: fixed;
        bottom: 0;
        left: 0;
        right: 0;
        height: 4rem;
    }

    .bar-invert {
        z-index: 98;
        backdrop-filter: invert();
    }

    .background-invert {
        filter: invert();
        background-color: var(--background-color);
        z-index: -99;
    }

    .sidebar {
        display: grid;
        grid-auto-flow: column;
        grid-auto-columns: 1fr;
        z-index: 99;
        background: linear-gradient(transparent, var(--background-color));
    }

    a, .dropdown-text {
        color: var(--text-color);
        text-decoration: none;
        background-color: var(--background-color);
        padding: 0.25rem 1rem;
    }
        
    .link {
        display: flex;
        justify-content: center;
        align-items: center;
        font-size: 1.25rem;
        font-family: Agave;
        width: 100%;
        border: none;
        background: none;
        transition: all ease-in-out 0.1s;
    }

    .dropdown {
        position: relative;
    }

    .dropdown-options {
        position: absolute;
        display: grid;
        justify-content: center;
        padding: 0.5rem 0;
        gap: 0.5rem;
        bottom: 4rem;
        left: 0;
        right: 0;

        .dropdown-option {
            background-color: transparent;
            display: block;
            padding: 0.25rem 1rem;
            backdrop-filter: invert();
            color: var(--background-color);
        }
    }
</style>