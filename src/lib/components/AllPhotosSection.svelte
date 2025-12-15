<script>
	// Import Svelte transition and animation utilities
	import { fade } from 'svelte/transition';
	import { flip } from 'svelte/animate';
	import PhotoCard from '$lib/components/PhotoCard.svelte';

	// Component props with default values
	let {
		photos = [],
		onDelete = () => {},
		onAddPhoto = () => {},
		crossfadeSend = null,
		crossfadeReceive = null,
		newlyAddedId = null
	} = $props();

	// Track sort direction
	let sortAscending = $state(true);

	// Compute filtered and sorted photos reactively
	// filter() keeps only photos where isDeleted is false
	// sort() orders by date - compares dates and returns earlier/later based on sortAscending
	let sortedPhotos = $derived(
		[...photos.filter((p) => !p.isDeleted)].sort((a, b) =>
			sortAscending ? a.date - b.date : b.date - a.date
		)
	);

	// Toggle between ascending and descending sort
	// !sortAscending inverts the boolean (true becomes false, false becomes true)
	function toggleSort() {
		sortAscending = !sortAscending;
	}
</script>

<!-- All Photos Section -->
<section class="mb-16">
	<div class="flex items-center justify-between mb-6 px-2">
		<h2 class="text-3xl font-bold text-white flex items-center gap-2">
			📷 All Photos ({sortedPhotos.length})
		</h2>

		<div class="flex items-center gap-3">
			<!-- Add Photo Button -->
			<button
				onclick={onAddPhoto}
				class="inline-flex items-center gap-2 rounded-lg bg-indigo-500 hover:bg-indigo-400 px-4 py-2 text-sm font-semibold shadow-lg transition"
			>
				<span class="text-lg">➕</span>
				Add new photo
			</button>

		  <!-- Sort Filter by Date (with FLIP animation) -->
			<button
				onclick={toggleSort}
				class="bg-gray-700 hover:bg-gray-600 text-white px-4 py-2 rounded-lg transition-colors duration-200 text-sm font-semibold"
				title="Click to toggle sort order - FLIP animation enabled"
			>
				📅 {sortAscending ? 'Oldest First ↑' : 'Newest First ↓'}
			</button>
		</div>
	</div>

	<!-- Photo grid with FLIP animation for sorting -->
	<!-- {#if} checks if array has items before rendering grid -->
	{#if sortedPhotos.length > 0}
		<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
			<!-- {#each} loops through sortedPhotos array, (photo.id) is the unique key for tracking -->
			{#each sortedPhotos as photo (photo.id)}
				<!-- Wrapper div with multiple Svelte animation -->
				<!-- animate:flip smoothly animates position changes when items reorder (duration in ms) -->
				<!-- in:crossfadeReceive plays when element enters (appears), key links it to crossfade pair -->
				<!-- out:crossfadeSend plays when element leaves (disappears), animates to matching key -->
				<div
					animate:flip={{ duration: 550 }}
					in:crossfadeReceive={{ key: photo.id }}
					out:crossfadeSend={{ key: photo.id }}
				>
					<PhotoCard {photo} isDeleted={false} {onDelete} />
				</div>
			{/each}
		</div>
	{:else}
  <!-- If no photos are available -->
		<div class="text-center py-12 text-gray-400">
			<p class="text-xl">No photos yet. Add one to get started! 🚀</p>
		</div>
	{/if}
</section>
