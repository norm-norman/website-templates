<script lang="ts">
	export type textCardContent = {
		text: string;
		level: string;
	};

	let { content }: { content: textCardContent } = $props();
	const { text, level } = content;
</script>

<div class="flex flex-col items-center justify-center">
	<h1 class="text-2xl font-bold">{level}</h1>
	<p class="text-lg">{text}</p>
</div>

<style lang="postcss">
	@reference "tailwindcss";

	:global(h1) {
		color: theme(--color-white);
	}
</style>
