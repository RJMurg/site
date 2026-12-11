<script lang="ts">
	import Navbar from '#lib/components/custom/navbar.svelte';
	import backlog from '#lib/contents/backlog.json';
	import Showcase from '#lib/components/custom/showcase.svelte';
</script>

<svelte:head>
	<title>RJM's Current Backlog</title>
</svelte:head>

<Navbar />

<Showcase categories={backlog.categories} imageDirectory="current" />
