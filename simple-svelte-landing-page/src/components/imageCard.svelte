<script lang="ts">
	export type imageCardContent = {
		image: string;
	};

	const { content }: { content: imageCardContent } = $props();
	const { image: imageUrl } = content;
</script>

<div class="flex flex-col items-center justify-center">
	<img src={imageUrl} alt="uploaded-image" />
</div>
