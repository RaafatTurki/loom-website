<script lang="ts">
	import Nav from '#lib/components/Nav.svelte';
	import Logo from '#lib/components/Logo.svelte';
	import CopyCommand from '#lib/components/CopyCommand.svelte';
	import TerminalDemo from '#lib/components/TerminalDemo.svelte';
	import { REPO, AUR, LLAMA_CPP } from '#lib/site.js';
	import Search from '@lucide/svelte/icons/search';
	import Gauge from '@lucide/svelte/icons/gauge';
	import SquareTerminal from '@lucide/svelte/icons/square-terminal';
	import HardDriveDownload from '@lucide/svelte/icons/hard-drive-download';
	import Server from '@lucide/svelte/icons/server';
	import Bookmark from '@lucide/svelte/icons/bookmark';
	import Stethoscope from '@lucide/svelte/icons/stethoscope';
	import Keyboard from '@lucide/svelte/icons/keyboard';
	import TriangleAlert from '@lucide/svelte/icons/triangle-alert';
	import Download from '@lucide/svelte/icons/download';
	import ArrowRight from '@lucide/svelte/icons/arrow-right';
	import FolderGit2 from '@lucide/svelte/icons/folder-git-2';
	import CircleDot from '@lucide/svelte/icons/circle-dot';
	import Scale from '@lucide/svelte/icons/scale';

	const features = [
		{
			icon: Search,
			title: 'Discover on Hugging Face',
			text: 'Browse GGUF models sorted by downloads, search and filter them, and see parameters, context and tags before you pull anything.'
		},
		{
			icon: Gauge,
			title: 'Know what fits',
			text: 'Every quant lists its size and how it fits your GPU: fits, tight or partly CPU. loom marks the one it recommends.'
		},
		{
			icon: SquareTerminal,
			title: 'Every flag explained',
			text: 'loom builds the llama-server command and writes a reason under each flag, so you learn llama.cpp instead of copying it.'
		},
		{
			icon: HardDriveDownload,
			title: 'Downloads that resume',
			text: 'Interrupted downloads pick up where they stopped. Gated models work once you give loom a Hugging Face token.'
		},
		{
			icon: Server,
			title: 'Serve or chat',
			text: 'Start a server with a web UI and an OpenAI-compatible API, or chat in the terminal. Activity shows each server and its live log.'
		},
		{
			icon: Bookmark,
			title: 'Profiles',
			text: 'loom remembers your last settings for each model. Save them as named profiles and start one with --profile.'
		},
		{
			icon: Stethoscope,
			title: 'Doctor',
			text: 'Checks llama.cpp, your GPU and memory, disk space and the Hugging Face token, and says how to fix what it finds.'
		},
		{
			icon: Keyboard,
			title: 'Your keys',
			text: 'Rebind any key in keys.conf. loom keys prints the defaults, and ? lists them inside the interface.'
		}
	];

	const shots = [
		{
			id: 'library',
			label: 'List',
			title: 'List your models and downloads in one place',
			text: 'Downloaded models with their size, context and GPU fit, next to downloads in progress.',
			alt: 'Library view: downloaded models with GPU fit, and a download in progress'
		},
		{
			id: 'discover',
			label: 'Discover',
			title: 'Discover models from Hugging Face',
			text: 'GGUF models sorted by downloads, with search, filters and tags.',
			alt: 'Discover view: GGUF models sorted by downloads'
		},
		{
			id: 'download',
			label: 'Download',
			title: 'Download the quant that fits',
			text: "Each quant's size, GPU fit and a note on its quality. The recommended pick is marked.",
			alt: "Quant picker: each quant's size, GPU fit and notes"
		},
		{
			id: 'run',
			label: 'Run',
			title: 'Run it',
			text: 'A running server, its address and its log. Open it in the browser or copy the command.',
			alt: 'Activity view: a running server and its log'
		}
	];

	let shot = $state(0);

	function onTabKey(e: KeyboardEvent) {
		const step = e.key === 'ArrowRight' ? 1 : e.key === 'ArrowLeft' ? -1 : 0;
		if (!step) return;
		e.preventDefault();
		shot = (shot + step + shots.length) % shots.length;
		document.getElementById(`tab-${shots[shot].id}`)?.focus();
	}

	const commands: [cmd: string, arg: string, what: string][] = [
		['loom', '', 'open the interface'],
		['loom run', 'phi4', 'start a model, explaining each flag'],
		['loom pull', 'owner/repo', 'download from Hugging Face'],
		['loom ls', '', 'list downloaded models'],
		['loom rm', 'phi4', 'delete a model'],
		['loom help', 'run', 'options of a command']
	];

	const backends = [
		{ name: 'CPU', note: 'out of the box' },
		{ name: 'Vulkan', note: 'most GPUs' },
		{ name: 'CUDA', note: 'NVIDIA' },
		{ name: 'ROCm', note: 'AMD' },
		{ name: 'Metal', note: 'macOS' }
	];
</script>

<a class="skip" href="#main">Skip to content</a>
<Nav />

<main id="main">
	<!-- Hero -->
	<section class="hero" id="top">
		<div class="glow" aria-hidden="true"></div>
		<div class="container hero-grid">
			<div class="hero-copy">
				<a class="pill" href={REPO}>
					<span class="pill-dot" aria-hidden="true"></span>
					Open source · MIT
				</a>
				<h1>Find, download and run <span class="hl">local LLMs</span>.</h1>
				<p class="lead">
					loom is a terminal interface for <a href={LLAMA_CPP}>llama.cpp</a>. It browses GGUF models on
					Hugging Face, shows which quant fits your GPU, and explains every flag it passes.
				</p>
				<div class="ctas">
					<a class="btn btn-primary" href="#install"><Download size={17} aria-hidden="true" />Install loom</a>
					<a class="btn btn-ghost" href={REPO}>View on GitHub<ArrowRight size={16} aria-hidden="true" /></a>
				</div>
				<div class="hero-cmd">
					<span class="hero-cmd-label">Arch Linux</span>
					<CopyCommand command="paru -S loom-cli-git ggml-vulkan" />
				</div>
			</div>
			<div class="hero-demo">
				<TerminalDemo />
			</div>
		</div>
	</section>

	<!-- Features -->
	<section class="section" id="features">
		<div class="container">
			<div class="section-head">
				<p class="eyebrow">Features</p>
				<h2>Everything between “which model?” and a running server.</h2>
				<p>One terminal app for finding a model, picking a quant your hardware can hold, and starting it with llama.cpp.</p>
			</div>
			<ul class="features">
				{#each features as f (f.title)}
					<li>
						<span class="glyph"><f.icon size={17} aria-hidden="true" /></span>
						<h3>{f.title}</h3>
						<p>{f.text}</p>
					</li>
				{/each}
			</ul>
		</div>
	</section>

	<!-- Preview -->
	<section class="section" id="preview">
		<div class="container">
			<div class="section-head">
				<p class="eyebrow">Preview</p>
				<h2>From search to server in four steps.</h2>
				<p>Screenshots of loom running in a terminal on Linux.</p>
			</div>

			<div class="preview">
				<div class="tabs" role="tablist" aria-label="Screenshots">
					{#each shots as s, i (s.id)}
						<button
							type="button"
							role="tab"
							id="tab-{s.id}"
							aria-selected={shot === i}
							aria-controls="panel-preview"
							tabindex={shot === i ? 0 : -1}
							onclick={() => (shot = i)}
							onkeydown={onTabKey}
						>
							<span class="step">{i + 1}</span>
							<span class="tab-text">
								<span class="tab-label">{s.label}</span>
								<span class="tab-desc">{s.text}</span>
							</span>
						</button>
					{/each}
				</div>

				<div class="shot" id="panel-preview" role="tabpanel" aria-labelledby="tab-{shots[shot].id}">
				<figure class="term">
					<div class="term-bar">
						<div class="dots" aria-hidden="true"><span></span><span></span><span></span></div>
						loom — {shots[shot].label.toLowerCase()}
					</div>
					<div class="shot-frame">
						{#each shots as s, i (s.id)}
							<img
								src="/screenshots/{s.id}.png"
								alt={s.alt}
								width="1280"
								height="710"
								loading={i === 0 ? 'eager' : 'lazy'}
								class:active={shot === i}
								aria-hidden={shot !== i}
							/>
						{/each}
					</div>
					<figcaption>{shots[shot].title}</figcaption>
				</figure>
				</div>
			</div>
		</div>
	</section>

	<!-- Install -->
	<section class="section" id="install">
		<div class="container">
			<div class="section-head">
				<p class="eyebrow">Install</p>
				<h2>Bring any build of llama.cpp.</h2>
				<p>
					loom runs models with <a href="{LLAMA_CPP}#quick-start">llama.cpp</a>. It runs on the CPU out of the
					box; for a GPU, pick a llama.cpp build for it.
				</p>
			</div>

			<div class="install-grid">
				<article class="card">
					<header>
						<h3>Arch Linux</h3>
						<a class="tag" href={AUR}>AUR · loom-cli-git</a>
					</header>
					<p>
						Pulls in llama.cpp. Add a GPU backend such as <code>ggml-vulkan</code>; <code>paru -Ss ggml</code>
						lists them all.
					</p>
					<CopyCommand command="paru -S loom-cli-git ggml-vulkan" />
				</article>

				<article class="card">
					<header>
						<h3>From source</h3>
						<span class="tag">Go 1.24+</span>
					</header>
					<p>Once llama.cpp is installed, build loom with the Go toolchain.</p>
					<CopyCommand command="git clone {REPO}" />
					<CopyCommand command="cd loom && go install ." />
				</article>
			</div>

			<div class="backends">
				<p class="backends-title">llama.cpp backends</p>
				<ul>
					{#each backends as b (b.name)}
						<li><strong>{b.name}</strong><span>{b.note}</span></li>
					{/each}
				</ul>
			</div>

			<p class="platform-note">
				<TriangleAlert class="warn-icon" size={16} aria-hidden="true" />
				loom is written and tested on Linux. macOS and Windows support is best effort.
			</p>
		</div>
	</section>

	<!-- Usage -->
	<section class="section" id="usage">
		<div class="container">
			<div class="section-head">
				<p class="eyebrow">Usage</p>
				<h2>One command opens it. A few more skip it.</h2>
				<p>
					Everything in the interface is also a command. <code>loom help &lt;command&gt;</code> shows a command's
					options, and <kbd>?</kbd> lists the keys inside the interface.
				</p>
			</div>

			<div class="usage-grid">
				<div class="term">
					<div class="term-bar">
						<div class="dots" aria-hidden="true"><span></span><span></span><span></span></div>
						loom help
					</div>
					<dl class="commands">
						{#each commands as [cmd, arg, what] (cmd)}
							<div>
								<dt><span class="c-cmd">{cmd}</span>{#if arg}&nbsp;<span class="c-arg">{arg}</span>{/if}</dt>
								<dd>{what}</dd>
							</div>
						{/each}
					</dl>
				</div>

				<div class="card gated">
					<h3>Gated models</h3>
					<p>
						Some models on Hugging Face need you to accept their terms first. loom marks them
						<span class="gated-tag">GATED</span> in Discover and Library.
					</p>
					<ol>
						<li>Open the model's page on huggingface.co and accept its terms.</li>
						<li>
							Create a <a href="https://huggingface.co/settings/tokens">read token</a>. A fine-grained token needs
							access to public gated repos.
						</li>
						<li>
							Give it to loom: run <code>hf auth login</code>, paste it into Config, or set
							<code>$LOOM_HF_TOKEN</code>.
						</li>
					</ol>
					<p class="muted">Without a token, gated downloads are refused and public models still work.</p>
				</div>
			</div>
		</div>
	</section>

	<!-- Open source -->
	<section class="section oss">
		<div class="container oss-inner">
			<Logo mark height={56} />
			<h2>Open source, MIT licensed.</h2>
			<p>Issues and pull requests are welcome.</p>
			<div class="ctas">
				<a class="btn btn-primary" href={REPO}><FolderGit2 size={17} aria-hidden="true" />Repository</a>
				<a class="btn btn-ghost" href="{REPO}/issues"><CircleDot size={16} aria-hidden="true" />Issues</a>
				<a class="btn btn-ghost" href="{REPO}/blob/master/LICENSE"><Scale size={16} aria-hidden="true" />License</a>
			</div>
		</div>
	</section>
</main>

<footer>
	<div class="container footer-inner">
		<p>© 2026 Raafat Turki · loom · MIT License</p>
		<p class="built">Go · Bubble Tea · llama.cpp</p>
	</div>
</footer>

<style>
	.skip {
		position: absolute;
		left: 16px;
		top: -48px;
		z-index: 20;
		padding: 8px 14px;
		border-radius: 6px;
		background: var(--accent);
		color: var(--accent-contrast);
		text-decoration: none;
	}

	.skip:focus {
		top: 12px;
	}

	/* Hero */
	.hero {
		position: relative;
		overflow: hidden;
		padding: 72px 0 96px;
	}

	.glow {
		position: absolute;
		inset: -200px 0 auto;
		height: 600px;
		background:
			radial-gradient(40% 50% at 75% 45%, color-mix(in srgb, var(--purple) 22%, transparent), transparent 70%),
			radial-gradient(30% 40% at 90% 20%, color-mix(in srgb, var(--pink) 14%, transparent), transparent 70%);
		pointer-events: none;
	}

	.hero-grid {
		position: relative;
		display: grid;
		gap: 56px;
		align-items: center;
	}

	@media (min-width: 980px) {
		.hero {
			padding: 104px 0 120px;
		}

		.hero-grid {
			grid-template-columns: 1fr 1.05fr;
		}
	}

	.pill {
		display: inline-flex;
		align-items: center;
		gap: 8px;
		padding: 4px 12px;
		border: 1px solid var(--border);
		border-radius: 999px;
		background: var(--bg-raised);
		font-family: var(--font-mono);
		font-size: 0.78rem;
		color: var(--text-muted);
		text-decoration: none;
	}

	.pill:hover {
		border-color: var(--border-strong);
	}

	.pill-dot {
		width: 7px;
		height: 7px;
		border-radius: 50%;
		background: var(--good);
	}

	h1 {
		margin-top: 24px;
		font-size: clamp(2.4rem, 6vw, 3.75rem);
		font-weight: 600;
		letter-spacing: -0.035em;
	}

	.hl {
		background: linear-gradient(90deg, var(--purple), var(--pink));
		-webkit-background-clip: text;
		background-clip: text;
		color: transparent;
	}

	.lead {
		margin-top: 20px;
		max-width: 520px;
		font-size: 1.15rem;
		color: var(--text-muted);
	}

	.lead a,
	.section-head a,
	.gated a {
		color: var(--accent);
		text-decoration-color: color-mix(in srgb, var(--accent) 35%, transparent);
		text-underline-offset: 3px;
	}

	.ctas {
		display: flex;
		flex-wrap: wrap;
		gap: 12px;
		margin-top: 32px;
	}

	.hero-cmd {
		margin-top: 28px;
		max-width: 440px;
	}

	.hero-cmd-label {
		display: block;
		margin-bottom: 8px;
		font-family: var(--font-mono);
		font-size: 0.75rem;
		color: var(--dim);
	}

	.hero-demo {
		min-width: 0;
	}

	/* Features */
	.features {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
		gap: 1px;
		margin: 0;
		padding: 0;
		list-style: none;
		background: var(--border);
		border: 1px solid var(--border);
		border-radius: 12px;
		overflow: hidden;
	}

	.features li {
		padding: 28px 24px 30px;
		background: var(--bg);
		transition: background 0.2s;
	}

	.features li:hover {
		background: var(--bg-tint);
	}

	.glyph {
		display: grid;
		place-items: center;
		width: 34px;
		height: 34px;
		margin-bottom: 18px;
		border: 1px solid var(--border);
		border-radius: 8px;
		background: var(--bg-raised);
		color: var(--accent);
	}

	.features h3 {
		font-size: 1rem;
		font-weight: 600;
		letter-spacing: -0.01em;
	}

	.features p {
		margin-top: 8px;
		font-size: 0.925rem;
		color: var(--text-muted);
	}

	/* Preview */
	.preview {
		display: grid;
		gap: 24px;
	}

	@media (min-width: 980px) {
		.preview {
			grid-template-columns: 300px 1fr;
			align-items: start;
		}
	}

	.tabs {
		display: grid;
		grid-template-columns: repeat(2, 1fr);
		gap: 8px;
	}

	@media (min-width: 640px) {
		.tabs {
			grid-template-columns: repeat(4, 1fr);
		}
	}

	@media (min-width: 980px) {
		.tabs {
			grid-template-columns: 1fr;
		}
	}

	.tabs button {
		display: flex;
		gap: 14px;
		align-items: flex-start;
		padding: 14px 16px;
		border: 1px solid var(--border);
		border-radius: 10px;
		background: transparent;
		color: var(--text);
		font: inherit;
		text-align: left;
		cursor: pointer;
		transition:
			border-color 0.15s,
			background 0.15s;
	}

	.tabs button:hover {
		background: var(--bg-tint);
	}

	.tabs button[aria-selected='true'] {
		border-color: var(--accent);
		background: color-mix(in srgb, var(--accent) 8%, var(--bg));
	}

	.step {
		flex: none;
		display: grid;
		place-items: center;
		width: 24px;
		height: 24px;
		border-radius: 6px;
		background: var(--bg-tint);
		border: 1px solid var(--border);
		font-family: var(--font-mono);
		font-size: 0.75rem;
		color: var(--dim);
	}

	[aria-selected='true'] .step {
		background: var(--accent);
		border-color: var(--accent);
		color: var(--accent-contrast);
	}

	.tab-text {
		display: grid;
		gap: 4px;
	}

	.tab-label {
		font-weight: 600;
		line-height: 24px;
	}

	.tab-desc {
		display: none;
		font-size: 0.85rem;
		line-height: 1.5;
		color: var(--text-muted);
	}

	@media (min-width: 980px) {
		.tab-desc {
			display: block;
		}
	}

	.shot {
		min-width: 0;
	}

	.shot figure {
		margin: 0;
	}

	.shot-frame {
		display: grid;
	}

	.shot-frame img {
		grid-area: 1 / 1;
		width: 100%;
		height: auto;
		opacity: 0;
		transition: opacity 0.25s;
	}

	.shot-frame img.active {
		opacity: 1;
	}

	.shot figcaption {
		padding: 12px 16px;
		border-top: 1px solid var(--term-edge);
		background: var(--term-bar);
		font-size: 0.875rem;
		color: var(--term-dim);
	}

	/* Install */
	.install-grid {
		display: grid;
		gap: 16px;
	}

	@media (min-width: 820px) {
		.install-grid {
			grid-template-columns: 1fr 1fr;
		}
	}

	.card {
		display: flex;
		flex-direction: column;
		gap: 14px;
		min-width: 0;
		padding: 24px;
		border: 1px solid var(--border);
		border-radius: 12px;
		background: var(--bg-raised);
	}

	.card header {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: space-between;
		gap: 8px;
	}

	.card h3 {
		font-size: 1.15rem;
		font-weight: 600;
	}

	.card p {
		color: var(--text-muted);
		font-size: 0.95rem;
	}

	.tag {
		padding: 2px 10px;
		border: 1px solid var(--border);
		border-radius: 999px;
		font-family: var(--font-mono);
		font-size: 0.75rem;
		color: var(--dim);
		text-decoration: none;
	}

	a.tag:hover {
		color: var(--text);
		border-color: var(--border-strong);
	}

	.backends {
		margin-top: 32px;
	}

	.backends-title {
		margin-bottom: 12px;
		font-family: var(--font-mono);
		font-size: 0.8rem;
		color: var(--dim);
	}

	.backends ul {
		display: flex;
		flex-wrap: wrap;
		gap: 8px;
		margin: 0;
		padding: 0;
		list-style: none;
	}

	.backends li {
		display: flex;
		gap: 8px;
		align-items: baseline;
		padding: 8px 14px;
		border: 1px solid var(--border);
		border-radius: 8px;
		font-size: 0.9rem;
	}

	.backends strong {
		font-weight: 600;
	}

	.backends span {
		color: var(--dim);
		font-size: 0.85rem;
	}

	.platform-note {
		display: flex;
		gap: 10px;
		align-items: center;
		margin-top: 24px;
		font-size: 0.9rem;
		color: var(--text-muted);
	}

	.platform-note :global(.warn-icon) {
		flex: none;
		color: var(--warn);
	}

	/* Usage */
	.usage-grid {
		display: grid;
		gap: 16px;
	}

	@media (min-width: 900px) {
		.usage-grid {
			grid-template-columns: 1.1fr 1fr;
			align-items: start;
		}
	}

	.commands {
		margin: 0;
		padding: 16px 20px 20px;
		font-family: var(--font-mono);
		font-size: 0.85rem;
	}

	.commands div {
		display: grid;
		gap: 2px 24px;
		padding: 6px 0;
	}

	@media (min-width: 560px) {
		.commands div {
			grid-template-columns: 22ch 1fr;
		}
	}

	.commands dt {
		white-space: nowrap;
	}

	.commands dd {
		margin: 0;
		color: var(--term-dim);
	}

	.c-cmd {
		color: var(--term-accent);
		font-weight: 600;
	}

	.c-arg {
		color: var(--term-flag);
		font-style: italic;
	}

	.gated ol {
		display: grid;
		gap: 10px;
		margin: 0;
		padding-left: 1.25em;
		font-size: 0.95rem;
	}

	.gated li::marker {
		font-family: var(--font-mono);
		color: var(--accent);
	}

	.gated-tag {
		padding: 1px 6px;
		border-radius: 4px;
		background: color-mix(in srgb, var(--warn) 15%, transparent);
		color: var(--warn);
		font-family: var(--font-mono);
		font-size: 0.75rem;
		font-weight: 600;
	}

	.muted {
		font-size: 0.875rem !important;
		color: var(--dim) !important;
	}

	kbd {
		padding: 0.1em 0.45em;
		border: 1px solid var(--border-strong);
		border-bottom-width: 2px;
		border-radius: 4px;
		font-size: 0.8em;
	}

	/* Open source */
	.oss {
		background: radial-gradient(50% 80% at 50% 100%, color-mix(in srgb, var(--purple) 12%, transparent), transparent 70%);
	}

	.oss-inner {
		display: flex;
		flex-direction: column;
		align-items: center;
		text-align: center;
	}

	.oss h2 {
		margin-top: 24px;
		font-size: clamp(1.8rem, 4vw, 2.5rem);
		font-weight: 600;
	}

	.oss p {
		margin-top: 12px;
		color: var(--text-muted);
	}

	.oss .ctas {
		justify-content: center;
	}

	/* Footer */
	footer {
		border-top: 1px solid var(--border);
		padding: 28px 0;
		font-size: 0.85rem;
		color: var(--dim);
	}

	.footer-inner {
		display: flex;
		flex-wrap: wrap;
		justify-content: space-between;
		gap: 8px 24px;
	}

	.built {
		font-family: var(--font-mono);
		font-size: 0.8rem;
	}
</style>
