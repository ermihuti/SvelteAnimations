<script>
	// Component props using Svelte 5 $props() rune
	let { photo = {}, onDelete = () => {}, onRestore = () => {}, isDeleted = false } = $props();
</script>

<!-- Photo card container with hover effects -->
<div
	class="relative bg-white rounded-lg shadow-lg overflow-hidden hover:shadow-xl transition-shadow duration-200 h-64 group"
>
	<!-- Conditional rendering: show image if available, otherwise show placeholder -->
	<!-- {#if} block checks if photo has imageUrl property -->
	{#if photo.imageUrl}
		<img src={photo.imageUrl} alt="Photo {photo.id}" class="w-full h-full object-cover" />
	{:else}
		<!-- Placeholder div with gradient background when image URL is missing -->
		<div
			class="w-full h-full bg-gradient-to-br from-blue-400 to-purple-500 flex items-center justify-center text-white text-sm font-semibold"
		>
			Photo {photo.id}
		</div>
	{/if}

	<!-- Top-left: Button that changes based on photo state -->
	<!-- Conditional rendering: show different button based on isDeleted prop -->
	{#if isDeleted}
		<!-- Restore button for deleted photos -->
		<!-- onclick with arrow function () => captures photo.id and passes to onRestore callback -->
		<button
			onclick={() => onRestore(photo.id)}
			class="absolute top-3 left-3 text-2xl bg-green-600 hover:bg-green-700 rounded-full p-2 transition-colors duration-200 text-white z-10"
			title="Restore photo"
		>
			♻️
		</button>
	{:else}
		<!-- Delete button for active photos -->
		<!-- onclick with arrow function () => captures photo.id and passes to onDelete callback -->
		<button
			onclick={() => onDelete(photo.id)}
			class="absolute top-3 left-3 text-2xl bg-red-600 hover:bg-red-700 rounded-full p-2 transition-colors duration-200 text-white opacity-0 group-hover:opacity-100 duration-200 z-10"
			title="Delete photo"
		>
			🗑️
		</button>
	{/if}

	<!-- Date display in bottom-right corner -->
	<!-- new Date(photo.date) creates a Date object from timestamp (milliseconds since Jan 1 1970) -->
	<!-- toLocaleDateString() converts Date to readable format based on browser locale (e.g., "12/15/2024") -->
	<div
		class="absolute bottom-3 right-3 bg-black bg-opacity-60 text-white text-xs px-2 py-1 rounded"
	>
		{new Date(photo.date).toLocaleDateString()}
	</div>
</div>
