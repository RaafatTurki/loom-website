<script lang="ts">
	import { onMount } from 'svelte';
	import Monitor from '@lucide/svelte/icons/monitor';
	import Moon from '@lucide/svelte/icons/moon';
	import Sun from '@lucide/svelte/icons/sun';

	type Theme = 'system' | 'dark' | 'light';
	const options = [
		{ value: 'system', label: 'System', icon: Monitor },
		{ value: 'dark', label: 'Dark', icon: Moon },
		{ value: 'light', label: 'Light', icon: Sun }
	] as const;

	let theme = $state<Theme>('system');

	onMount(() => {
		const t = document.documentElement.dataset.theme;
		if (t === 'dark' || t === 'light') theme = t;
	});

	function set(value: Theme) {
		theme = value;
		const root = document.documentElement;
		if (value === 'system') delete root.dataset.theme;
		else root.dataset.theme = value;
		try {
			if (value === 'system') localStorage.removeItem('theme');
			else localStorage.setItem('theme', value);
		} catch {
			// Storage may be unavailable; the choice still applies for this visit.
		}
	}
</script>

<div class="toggle" role="radiogroup" aria-label="Color theme">
	{#each options as o (o.value)}
		<button
			type="button"
			role="radio"
			aria-checked={theme === o.value}
			aria-label={o.label}
			title={o.label}
			onclick={() => set(o.value)}
		>
			<o.icon size={14} aria-hidden="true" />
		</button>
	{/each}
</div>

<style>
	.toggle {
		display: flex;
		padding: 3px;
		gap: 2px;
		border: 1px solid var(--border);
		border-radius: 8px;
	}

	button {
		display: grid;
		place-items: center;
		width: 28px;
		height: 26px;
		border: 0;
		border-radius: 5px;
		background: transparent;
		color: var(--dim);
		cursor: pointer;
	}

	button:hover {
		color: var(--text);
	}

	button[aria-checked='true'] {
		background: var(--bg-tint);
		color: var(--text);
	}
</style>
