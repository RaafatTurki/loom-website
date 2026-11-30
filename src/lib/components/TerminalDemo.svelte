<script lang="ts">
	// Mirrors what `loom run` prints: the model, the llama-server command it builds
	// with a reason under every flag, then where it's serving.
	const args: [flag: string, why: string][] = [
		['-m …/phi4-mini.gguf', 'the model file'],
		['--fit-ctx 4096', "context uses the model's maximum when memory allows, shrinking to fit but never below 4k tokens"],
		['-ngl all', "every layer on the GPU (fails to load if it doesn't fit)"],
		['--host 127.0.0.1', 'only this machine can connect'],
		['--port 8080', 'where the web UI and API are served']
	];
</script>

<div class="term" aria-label="Example: loom run phi4-mini explains each llama-server flag">
	<div class="term-bar">
		<div class="dots" aria-hidden="true"><span></span><span></span><span></span></div>
		~ — loom run
	</div>
	<div class="body">
		<div class="l" style="--i: 0"><span class="dim">$</span> loom run phi4-mini</div>
		<div class="l" style="--i: 1">phi4-mini&nbsp; <span class="dim">2.5 GB</span></div>
		<div class="l gap" style="--i: 2"><b>llama-server</b></div>
		{#each args as [flag, why], i (flag)}
			<div class="l" style="--i: {3 + i}">
				<div class="flag">{flag}</div>
				<div class="why dim">{why}</div>
			</div>
		{/each}
		<div class="l gap" style="--i: 8">
			Serving on <span class="link">http://127.0.0.1:8080</span>
			<span class="dim">(web UI; OpenAI API at /v1). Ctrl-C to stop.</span>
		</div>
		<div class="l" style="--i: 9">
			<span class="good">srv&nbsp; server_on_li: listening on http://127.0.0.1:8080</span><span class="cursor" aria-hidden="true"></span>
		</div>
	</div>
</div>

<style>
	.body {
		padding: 18px 20px 22px;
		font-family: var(--font-mono);
		font-size: 0.8rem;
		line-height: 1.7;
		overflow-wrap: anywhere;
	}

	.gap {
		margin-top: 1.7em;
	}

	.flag {
		padding-left: 2ch;
	}

	.why {
		padding-left: 5ch;
	}

	.l {
		animation: reveal 0.35s both;
		animation-delay: calc(var(--i) * 140ms + 200ms);
	}

	@keyframes reveal {
		from {
			opacity: 0;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.l {
			animation: none;
		}
	}

	b {
		font-weight: 600;
	}

	.dim {
		color: var(--term-dim);
	}

	.flag {
		color: var(--term-flag);
	}

	.good {
		color: var(--term-good);
	}

	.link {
		color: var(--term-flag);
		text-decoration: underline;
		text-decoration-color: color-mix(in srgb, var(--term-flag) 40%, transparent);
		text-underline-offset: 3px;
	}

	.cursor {
		display: inline-block;
		width: 0.6em;
		height: 1.1em;
		margin-left: 2px;
		vertical-align: -0.2em;
		background: var(--term-accent);
		animation: blink 1.1s steps(1) infinite;
	}

	@keyframes blink {
		50% {
			opacity: 0;
		}
	}
</style>
