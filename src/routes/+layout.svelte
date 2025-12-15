<script>
	// Import global styles
	import '../app.css';
	// Import favicon image
	import favicon from '$lib/assets/favicon.svg';

	// Get children components from props (Svelte 5 runes syntax)
	let { children } = $props();
</script>

<!-- Set page favicon in the document head -->
<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<!-- Render child routes -->
{@render children()}
