<script lang="ts">
	import ShowcaseCard from '#lib/components/custom/showcaseCard.svelte';
	import type { categories as categoriesType } from '../../../ambient';

	let {
		title,
		categories,
		imageDirectory,
		noimage = false
	}: {
		title?: string;
		categories: categoriesType;
		imageDirectory: string;
		noimage: boolean;
	} = $props();
</script>

<svelte:head>
	<title>RJM - {title}</title>
</svelte:head>

<section class="w-full max-w-[112rem] overflow-visible px-4 lg:px-8">
	{#if title}
		<h1 class="mt-20 text-center text-4xl">{title}</h1>
	{/if}

	<div class="mb-10">
		{#each categories as category (category.title)}
			<h2 class="mt-20 text-center text-2xl font-bold lg:text-3xl lg:font-semibold">
				{category.title}
			</h2>
			<!-- flex-wrap rather than grid so an incomplete last row is centred -->
			<div class="flex w-full flex-wrap justify-center gap-6 transition-all duration-200">
				{#each category.items as item (item.title)}
					<div class="flex w-full justify-center sm:w-[22rem] xl:w-[calc((100%-3rem)/3)]">
						<ShowcaseCard
							title={item.title}
							image={'/' + imageDirectory + '/' + item.image}
							link={item.link}
							subtitle={item.shortDescription}
							description={item.description}
							{noimage}
						/>
					</div>
				{/each}
			</div>
		{/each}
	</div>
</section>
