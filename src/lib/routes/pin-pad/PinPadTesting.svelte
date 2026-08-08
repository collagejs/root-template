<script lang="ts">
    import { importMap } from "@collagejs/vite-aim/im";
</script>

<div class="big">
    <span class="wait-text cjs-text-muted">Testing the PIN pad server.  Please wait...</span>
    <span class="cjs-text-muted">({importMap?.imports?.['@cjs-gallery/pinPad']})</span>
</div>

<style>
    .big {
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        padding-top: 10rem;
    }

    .wait-text {
        font-size: 1.5rem;
    }
</style>
