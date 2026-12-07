<script lang="ts">
	import * as Card from '#lib/components/shad/ui/card/index.js';
	import { ExternalLink } from 'lucide-svelte';
	import { resolve } from '$app/paths';

	let {
		title,
		image,
		link,
		subtitle,
		description,
		noimage = false
	}: {
		title: string;
		image: string;
		link: string;
		subtitle: string;
		description: [string];
		noimage: boolean;
	} = $props();
</script>

<Card.Root class="m-5 max-w-[36rem] min-w-[16rem] flex-1">
	<Card.Header class="align-center flex flex-col items-center">
		{#if !noimage}
			{#if image !== '/portfolio/'}
				<img src={image} alt={title} class="h-20 w-20 rounded-md object-cover" />
			{:else}
				<img src="white.webp" alt="Placeholder" class="h-20 w-20 object-cover" />
			{/if}
		{/if}

		{#if link}
			<a
				href={link.startsWith('http') ? link : resolve(link)}
				target="_blank"
				class="flex flex-row items-center hover:text-gray-400"
			>
				<Card.Title class="text-bold text-center text-4xl">{title}</Card.Title>
				<ExternalLink class="m-0 ml-2 h-6 w-6 p-0" />
			</a>
		{:else}
			<Card.Title class="text-bold text-center text-4xl">{title}</Card.Title>
		{/if}

		<Card.Description>{subtitle}</Card.Description>
	</Card.Header>
	<Card.Content>
		<ul class="list-disc">
			{#each description as line (line)}
				<li class="m-2">{line}</li>
			{/each}
		</ul>
	</Card.Content>
</Card.Root>
