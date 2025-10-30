<script>
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';
	import { onMount } from 'svelte';

	let { children } = $props();
	let currentTheme = $state('rose-pine-light');

	onMount(() => {
		// Check system preference on mount
		const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
		currentTheme = prefersDark ? 'rose-pine-dark' : 'rose-pine-light';
		applyTheme(currentTheme);

		// Listen for system theme changes
		const mediaQuery = window.matchMedia('(prefers-color-scheme: dark)');
		mediaQuery.addEventListener('change', (e) => {
			currentTheme = e.matches ? 'rose-pine-dark' : 'rose-pine-light';
			applyTheme(currentTheme);
		});
	});

	function applyTheme(theme) {
		document.documentElement.setAttribute('data-theme', theme);
	}

	function toggleTheme() {
		currentTheme = currentTheme === 'rose-pine-light' ? 'rose-pine-dark' : 'rose-pine-light';
		applyTheme(currentTheme);
	}
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div class="min-h-screen bg-base-100 text-base-content transition-colors duration-300">
	<div class="fixed top-4 right-4 z-50">
		<button
			onclick={toggleTheme}
			class="btn btn-circle btn-sm"
			aria-label="Toggle dark mode"
			title={currentTheme === 'rose-pine-dark' ? 'Switch to light mode' : 'Switch to dark mode'}
		>
			{#if currentTheme === 'rose-pine-dark'}
				☀️
			{:else}
				🌙
			{/if}
		</button>
	</div>

	{@render children()}
</div>
