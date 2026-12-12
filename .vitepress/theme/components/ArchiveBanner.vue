<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from "vue";

const NEW_RESOURCE_URL = "https://alexseiff.github.io/ap2_lernapp/#/";

const banner = ref<HTMLElement | null>(null);
let resizeObserver: ResizeObserver | undefined;

/**
 * VitePress positions the navbar, sidebar, local nav and content based on
 * `--vp-layout-top-height`. Keep it in sync with the real banner height so
 * nothing ends up hidden behind the banner.
 */
function syncLayoutOffset() {
    const element = banner.value;
    if (!element) return;
    document.documentElement.style.setProperty(
        "--vp-layout-top-height",
        `${element.offsetHeight}px`,
    );
}

onMounted(() => {
    syncLayoutOffset();

    if (typeof ResizeObserver === "undefined") {
        window.addEventListener("resize", syncLayoutOffset);
        return;
    }

    resizeObserver = new ResizeObserver(syncLayoutOffset);
    if (banner.value) resizeObserver.observe(banner.value);
});

onBeforeUnmount(() => {
    resizeObserver?.disconnect();
    window.removeEventListener("resize", syncLayoutOffset);
});
</script>

<template>
    <div ref="banner" class="archive-banner" role="region" aria-label="Hinweis zum Archivstatus">
        <p class="archive-banner__text">
            <strong>Archiv:</strong> Dieses Wiki wird nicht mehr aktualisiert. Eine aktuelle
            Lernressource findest du unter
            <a
                class="archive-banner__link"
                :href="NEW_RESOURCE_URL"
                target="_blank"
                rel="noopener noreferrer"
            >
                https://alexseiff.github.io/ap2_lernapp/#/
            </a>
        </p>
    </div>
</template>

<style scoped>
.archive-banner {
    position: fixed;
    top: 0;
    right: 0;
    left: 0;
    z-index: var(--vp-z-index-layout-top);
    border-bottom: 1px solid var(--vp-c-brand-2);
    padding: 8px 16px;
    background-color: var(--vp-c-brand-1);
    color: var(--vp-c-white);
}

.archive-banner__text {
    margin: 0 auto;
    max-width: var(--vp-layout-max-width);
    font-size: 13px;
    line-height: 1.5;
    text-align: center;
}

.archive-banner__link {
    color: inherit;
    font-weight: 600;
    text-decoration: underline;
    text-underline-offset: 2px;
    white-space: nowrap;
}

.archive-banner__link:hover {
    color: var(--vp-c-white);
    text-decoration-thickness: 2px;
}

.archive-banner__link:focus-visible {
    border-radius: 2px;
    outline: 2px solid var(--vp-c-white);
    outline-offset: 2px;
}

@media (max-width: 890px) {
    .archive-banner {
        padding: 7px 12px;
    }

    .archive-banner__text {
        font-size: 12px;
        line-height: 1.4;
    }
}
</style>
