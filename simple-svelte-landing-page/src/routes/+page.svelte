<script lang="ts">
	import sectionsData from '../data/sections.json';
	import TextCard, { type textCardContent } from '../components/textCard.svelte';
	import CodeCard, { type codeCardContent } from '../components/codeCard.svelte';
	import ImageCard, { type imageCardContent } from '../components/imageCard.svelte';
	import MarkdownCard, { type markdownCardContent } from '../components/markdownCard.svelte';

	type CardContent = textCardContent | codeCardContent | imageCardContent | markdownCardContent;
	type CardData = {
		type: string;
		content: CardContent;
	};
	let sectionState: CardData[] = $state(sectionsData.sections);

	const addSection = (section: CardData) => {
		console.log(sectionState);
		sectionState.push({ type: section.type, content: section.content });
	};
</script>

<h1 class="text-8xl font-bold">Collate</h1>
<button class="bg-blue-500 text-white px-4 py-2 rounded-md">Get Started</button>
<button class="bg-blue-500 text-white px-4 py-2 rounded-md">GitHub Repo</button>

<div class="flex flex-col items-center justify-center h-screen">
	<h2 class="text-4xl font-bold">Add a section</h2>
	<div class="flex flex-row gap-2 items-center justify-center">
		<button
			class="bg-blue-500 text-white px-4 py-2 rounded-md"
			onclick={() => addSection({ type: 'text', content: { text: 'Text', level: 'p' } })}
			>Add Text</button
		>
		<button
			class="bg-blue-500 text-white px-4 py-2 rounded-md"
			onclick={() =>
				addSection({ type: 'code', content: { text: 'Code', language: 'javascript' } })}
			>Add Code</button
		>
		<button
			class="bg-blue-500 text-white px-4 py-2 rounded-md"
			onclick={() => addSection({ type: 'markdown', content: { markdown: 'Markdown' } })}
			>Add Markdown</button
		>
	</div>
	{#each sectionState as section}
		<div class="flex flex-col items-center justify-center">
			{#if section.type === 'text'}
				<TextCard content={section.content as textCardContent} />
			{:else if section.type === 'code'}
				<CodeCard content={section.content as codeCardContent} />
			{:else if section.type === 'markdown'}
				<MarkdownCard content={section.content as markdownCardContent} />
			{/if}
		</div>
	{/each}
</div>

<style lang="postcss">
	@reference "tailwindcss";

	:global(html) {
		background-color: theme(--color-gray-900);
	}

	:global(body) {
		padding: 2rem;
	}

	:global(h1) {
		color: theme(--color-white);
	}
</style>
