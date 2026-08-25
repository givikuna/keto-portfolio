<script>
    import TreeItem from "./TreeItem.svelte";

    import { galleries } from "../lib/store";

    const pages = [
        { type: "about", id: "about", name: "About" },
        { type: "pricing", id: "pricing", name: "Pricing" },
    ];
</script>

<div class="tree">
    <div class="section">
        <h3>Galleries</h3>
        {#each $galleries as gallery (gallery.id)}
            <TreeItem
                type="gallery"
                item={gallery}
                children={gallery.albums}
                parentId={gallery.id}
                depth={0}
            />
        {/each}
    </div>

    <div class="section">
        <h3>Pages</h3>
        {#each pages as page (page.id)}
            <TreeItem
                type={page.type}
                item={page}
                children={[]}
                parentId={null}
                depth={0}
            />
        {/each}
    </div>
</div>

<style>
    .tree {
        padding: 0.25rem 0;
    }
    .section h3 {
        margin: 0.5rem 0 0.2rem 0;
        font-size: 0.9rem;
        text-transform: uppercase;
        color: #555;
    }
</style>
