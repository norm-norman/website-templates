<script lang="ts">
	export type markdownCardContent = {
		markdown: string;
	};

	let { content }: { content: markdownCardContent } = $props();
	console.log(content);
	let markdown: string = $state(content.markdown);
</script>

<div class="flex flex-col items-center justify-center">
	<textarea
		bind:value={markdown}
		class="w-full h-full bg-gray-800 text-white p-4 rounded-md"
		placeholder="Enter your markdown here"
		oninput={(e) => {
			markdown = (e.target as HTMLTextAreaElement).value;
		}}
	></textarea>
</div>
