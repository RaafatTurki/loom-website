<script lang="ts">
	// loom's logo with the wordmark drawn in currentColor, so it follows the theme.
	let { mark = false, height = 24 }: { mark?: boolean; height?: number } = $props();
</script>

<svg
	xmlns="http://www.w3.org/2000/svg"
	viewBox={mark ? '9 9 126 126' : '1 1 503 142'}
	{height}
	role="img"
	aria-label="loom"
>
	<g fill="#FF5F87">
		<rect x="45" y="9" width="54" height="30" />
		<rect x="9" y="57" width="42" height="30" />
		<rect x="93" y="57" width="42" height="30" />
		<rect x="45" y="105" width="54" height="30" />
	</g>
	<g fill="#8A63D2">
		<rect x="9" y="9" width="30" height="42" />
		<rect x="9" y="93" width="30" height="42" />
		<rect x="57" y="45" width="30" height="54" />
		<rect x="105" y="9" width="30" height="42" />
		<rect x="105" y="93" width="30" height="42" />
	</g>
	{#if !mark}
		<g fill="currentColor">
			<rect x="180" y="9" width="18" height="126" />
			<path fill-rule="evenodd" d="M220 60h56v75h-56zM238 78v39h20v-39z" />
			<path fill-rule="evenodd" d="M290 60h56v75h-56zM308 78v39h20v-39z" />
			<rect x="360" y="60" width="84" height="18" />
			<rect x="360" y="60" width="18" height="75" />
			<rect x="393" y="60" width="18" height="75" />
			<rect x="426" y="60" width="18" height="75" />
		</g>
		<rect x="458" y="117" width="38" height="18" fill="#FF5F87" />
	{/if}
</svg>
