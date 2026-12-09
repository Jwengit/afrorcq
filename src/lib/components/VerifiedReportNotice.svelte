<script lang="ts">
	import { resolve } from '$app/paths';
</script>

<a
	href={resolve('/pricing')}
	class="inline-flex items-center gap-2 rounded-md py-1 text-xs font-medium text-gray-500 hover:text-gray-700"
>
	<svg
		class="h-4 w-4 shrink-0 text-gray-400"
		viewBox="0 0 24 24"
		fill="none"
		stroke="currentColor"
		stroke-width="2"
		stroke-linecap="round"
		stroke-linejoin="round"
		aria-hidden="true"
	>
		<rect x="4" y="11" width="16" height="10" rx="2" />
		<path d="M8 11V7a4 4 0 0 1 8 0v4" />
	</svg>
	<span>Reporting is available to verified members</span>
</a>
