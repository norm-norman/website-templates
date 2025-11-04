<script lang="ts">
	export type codeCardContent = {
		text: string;
		language: string;
	};
	let { content }: { content: codeCardContent } = $props();
	const { text, language } = content;
</script>

<div class="flex flex-col items-center justify-center">
	<h3 class="text-2xl font-bold">{language}</h3>
	<p class="text-lg">{text}</p>
</div>
