<script lang="ts">
	import Copy from '@lucide/svelte/icons/copy';
	import Check from '@lucide/svelte/icons/check';

	let { command, prompt = '$' }: { command: string; prompt?: string } = $props();

	let copied = $state(false);
	let timer: ReturnType<typeof setTimeout>;

	async function copy() {
		try {
			await navigator.clipboard.writeText(command);
			copied = true;
			clearTimeout(timer);
			timer = setTimeout(() => (copied = false), 1600);
		} catch {
			// Clipboard can be blocked (insecure origin, permissions); the text stays selectable.
		}
	}
</script>

<div class="cmd">
	<code><span class="prompt" aria-hidden="true">{prompt}</span>{command}</code>
	<button type="button" onclick={copy} aria-label={copied ? 'Copied' : `Copy: ${command}`}>
		{#if copied}
			<Check size={15} aria-hidden="true" />
		{:else}
			<Copy size={15} aria-hidden="true" />
		{/if}
	</button>
</div>

<style>
	.cmd {
		display: flex;
		align-items: center;
		gap: 8px;
		min-width: 0;
		padding: 4px 4px 4px 14px;
		border: 1px solid var(--border);
		border-radius: 8px;
		background: var(--bg-tint);
	}

	code {
		flex: 1;
		min-width: 0;
		overflow-x: auto;
		white-space: nowrap;
		font-size: 0.875rem;
		padding: 8px 0;
		border: 0;
		background: none;
		scrollbar-width: none;
	}

	.prompt {
		color: var(--dim);
		margin-right: 0.75ch;
		user-select: none;
	}

	button {
		flex: none;
		display: grid;
		place-items: center;
		width: 34px;
		height: 34px;
		border: 0;
		border-radius: 6px;
		background: transparent;
		color: var(--dim);
		cursor: pointer;
	}

	button:hover {
		color: var(--text);
		background: var(--bg-raised);
	}
</style>
