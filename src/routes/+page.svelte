<script>
	// Import Svelte animation utilities
	import { crossfade } from 'svelte/transition';
	import { fade } from 'svelte/transition';
	// Import section components
	import AllPhotosSection from '$lib/components/AllPhotosSection.svelte';
	import DeletedPhotosSection from '$lib/components/DeletedPhotosSection.svelte';

	// Import all photo assets
	import photo1 from '$lib/assets/images/photo1.jpg';
	import photo2 from '$lib/assets/images/photo2.jpg';
	import photo3 from '$lib/assets/images/photo3.jpg';
	import photo4 from '$lib/assets/images/photo4.jpg';
	import photo5 from '$lib/assets/images/photo5.jpg';
	import photo6 from '$lib/assets/images/photo6.jpg';
	import photo7 from '$lib/assets/images/photo7.jpg';
	import photo8 from '$lib/assets/images/photo8.jpg';
	import photo9 from '$lib/assets/images/photo9.jpg';
	import photo10 from '$lib/assets/images/photo10.jpg';

	// Array containing all imported photos
	const imagePool = [
		photo1,
		photo2,
		photo3,
		photo4,
		photo5,
		photo6,
		photo7,
		photo8,
		photo9,
		photo10
	];

	// Setup crossfade transition for smooth photo movements
	const [send, receive] = crossfade({
		duration: 550,
		fallback: fade // Use fade when no matching crossfade pair exists
	});

	// Track sorting order
	let sortAscending = $state(true);
	// Track newly added photo ID for highlighting
	let newlyAddedId = $state(null);

	// Initialize photos state with metadata
	// map() transforms each image URL into an object with id, imageUrl, date, and isDeleted properties
	let photos = $state(
		imagePool.map((imageUrl, idx) => ({
			id: idx + 1,
			imageUrl,
			date: new Date(2024, 0, idx + 1).getTime(),
			isDeleted: false
		}))
	);

	// Add a new photo to the gallery
	function addPhoto() {
		// reduce() iterates through photos array to find the maximum ID value, then add 1
		// start with 0, compare each photo's id with current max, return the highest one
		const nextId = photos.reduce((max, p) => Math.max(max, p.id), 0) + 1;
		// Cycle through image pool for new photo
		const imageUrl = imagePool[(nextId - 1) % imagePool.length];

		// Add new photo with current timestamp
		photos = [
			...photos,
			{
				id: nextId,
				imageUrl,
				date: Date.now(),
				isDeleted: false
			}
		];

		// Highlight new photo temporarily
		newlyAddedId = nextId;
		// setTimeout() waits 550ms (same as animation duration) before clearing highlight
		setTimeout(() => {
			newlyAddedId = null;
		}, 550);
	}

	// Mark photo as deleted
	// map() creates new array, checks if each photo's id matches, updates matching photo with isDeleted: true
	function deletePhoto(id) {
		photos = photos.map((photo) => (photo.id === id ? { ...photo, isDeleted: true } : photo));
	}

	// Restore deleted photo
	// map() updates only the photo with matching id to set isDeleted: false
	function restorePhoto(id) {
		photos = photos.map((photo) => (photo.id === id ? { ...photo, isDeleted: false } : photo));
	}

	// Toggle between ascending and descending sort
	// !sortAscending inverts the boolean value (true becomes false, false becomes true)
	function toggleSort() {
		sortAscending = !sortAscending;
	}
</script>

<main class="min-h-screen bg-slate-900 text-white">
	<div class="max-w-6xl mx-auto px-4 py-12 space-y-12">
		<header class="text-center py-8">
			<h1 class="text-5xl font-bold">Photo Gallery</h1>
		</header>

		<!-- Pass props to AllPhotosSection component -->
		<AllPhotosSection
			{photos}
			onDelete={deletePhoto}
			onAddPhoto={addPhoto}
			crossfadeSend={send}
			crossfadeReceive={receive}
			{sortAscending}
			onToggleSort={toggleSort}
			{newlyAddedId}
		/>

		<!-- Pass props to DeletedPhotosSection component -->
		<DeletedPhotosSection
			{photos}
			onDelete={deletePhoto}
			onRestore={restorePhoto}
			crossfadeSend={send}
			crossfadeReceive={receive}
			{sortAscending}
			onToggleSort={toggleSort}
		/>
	</div>
</main>
