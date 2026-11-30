<script lang="ts">
	import '../app.css';
	import favicon from '#lib/assets/favicon.svg';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>loom — find, download and run local LLMs</title>
	<meta
		name="description"
		content="A terminal interface for llama.cpp: browse GGUF models on Hugging Face, download the quant that fits your GPU, and run it with every flag explained."
	/>
	<meta property="og:title" content="loom" />
	<meta
		property="og:description"
		content="Find, download and run local LLMs with llama.cpp, from a terminal interface that explains every flag it passes."
	/>
	<meta property="og:image" content="/og.png" />
	<meta name="theme-color" content="#0b0b0d" media="(prefers-color-scheme: dark)" />
	<meta name="theme-color" content="#fbfbfd" media="(prefers-color-scheme: light)" />
</svelte:head>

{@render children()}
