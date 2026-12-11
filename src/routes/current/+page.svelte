<script lang="ts">
	import Navbar from '#lib/components/custom/navbar.svelte';
	import backlog from '#lib/contents/backlog.json';
	import Showcase from '#lib/components/custom/showcase.svelte';
</script>

<Navbar />

<Showcase categories={backlog.categories} imageDirectory="current" title="Backlog" />
