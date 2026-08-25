<script>
    import { dndzone } from "svelte-dnd-action";

    import PictureItem from "./PictureItem.svelte";

    import { reorderPictures, fetchGalleries } from "../lib/api";
    import { galleries } from "../lib/store";

    export let albumID;
    export let pictures;

    let oldPics = [];

    function handleConsider() {
        oldPics = [...pictures];
    }

    async function handleFinalize(e) {
        const newItems = e.detail.items;
        if (!newItems) return;
        await reorderPictures(
            albumID,
            newItems.map((p) => p.id),
        );
        const data = await fetchGalleries();
        galleries.set(data);
    }
</script>

<div
    use:dndzone={{ items: pictures, type: "picture", flipDurationMs: 200 }}
    on:consider={handleConsider}
    on:finalize={handleFinalize}
>
    {#each pictures as pic (pic.id)}
        <PictureItem {pic} />
    {/each}
</div>

<style>
    div {
        display: flex;
        flex-wrap: wrap;
        gap: 0.5rem;
        margin-top: 0.5rem;
    }
</style>
