<script lang="ts">
	import Logo from './Logo.svelte';
	import ThemeToggle from './ThemeToggle.svelte';
	import { REPO } from '#lib/site.js';

	const links = [
		{ href: '#features', label: 'Features' },
		{ href: '#preview', label: 'Preview' },
		{ href: '#install', label: 'Install' },
		{ href: '#usage', label: 'Usage' }
	];
</script>

<header>
	<nav class="container" aria-label="Main">
		<a class="brand" href="#top" aria-label="loom home"><Logo height={22} /></a>
		<ul>
			{#each links as l (l.href)}
				<li><a href={l.href}>{l.label}</a></li>
			{/each}
		</ul>
		<div class="end">
			<a class="gh" href={REPO} aria-label="loom on GitHub">
				<svg viewBox="0 0 16 16" width="18" height="18" aria-hidden="true" fill="currentColor"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z" /></svg>
				<span>GitHub</span>
			</a>
			<ThemeToggle />
		</div>
	</nav>
</header>

<style>
	header {
		position: sticky;
		top: 0;
		z-index: 10;
		background: color-mix(in srgb, var(--bg) 82%, transparent);
		backdrop-filter: blur(12px);
		-webkit-backdrop-filter: blur(12px);
		border-bottom: 1px solid var(--border);
	}

	nav {
		display: flex;
		align-items: center;
		gap: 32px;
		height: 60px;
	}

	.brand {
		display: flex;
		color: var(--text);
	}

	ul {
		display: none;
		gap: 4px;
		margin: 0;
		padding: 0;
		list-style: none;
	}

	ul a,
	.gh {
		display: flex;
		align-items: center;
		gap: 8px;
		padding: 6px 10px;
		border-radius: 6px;
		font-size: 0.9rem;
		color: var(--text-muted);
		text-decoration: none;
	}

	ul a:hover,
	.gh:hover {
		color: var(--text);
		background: var(--bg-tint);
	}

	.end {
		display: flex;
		align-items: center;
		gap: 8px;
		margin-left: auto;
	}

	.gh span {
		display: none;
	}

	@media (min-width: 760px) {
		ul {
			display: flex;
		}

		.gh span {
			display: inline;
		}
	}
</style>
