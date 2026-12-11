<script lang="ts">
	import { page } from '$app/state';
	import brandMark from '../../../../assets/brand/icon.svg';
	import SettingsDialog from '#lib/components/settings/SettingsDialog.svelte';
	import { elements } from '#lib/data/elements.generated.ts';
	import { openPalette } from '#lib/search/palette.svelte.ts';

	// The switch is two links, not a toggle with state: the URL is the view, so
	// it deep-links, it prints, and it survives the back button. `/list` is a real
	// route for exactly that reason.
	const views = [
		{ href: '/', label: 'Table' },
		{ href: '/list', label: 'List' },
		{ href: '/trends', label: 'Trends' },
		{ href: '/compare', label: 'Compare' }
	];

	const here = $derived(page.url.pathname.startsWith('/element/') ? '/' : page.url.pathname);

	const isMac = /Mac|iPhone|iPad/.test(navigator.platform);
</script>

<!-- Stacked on a phone and one line from 640px up: as a wrapping flex row the
     two groups shrink into each other instead, which put the count under the
     title and the settings trigger under the switch. -->
<header
	class="app-header mx-auto mb-4 flex w-full max-w-[100rem] flex-col items-start gap-3 sm:flex-row sm:flex-wrap sm:items-center sm:justify-between"
>
	<div class="flex flex-wrap items-center gap-3">
		<img src={brandMark} alt="" class="block h-8 w-8 rounded object-contain" width="32" height="32" />
		<h1 class="font-display text-xl font-bold tracking-tight">Lolia</h1>
		<span class="count-chip">{elements.length} elements</span>
	</div>

	<!-- Screen-only: a printed sheet has nothing to press. `layout.css` hides
	     this block in `@media print`, which is why it is named here. -->
	<div class="app-controls flex flex-wrap items-center gap-2">
		<!-- Full width on a phone so the view switch owns one row and the two
		     triggers share the next. Left to wrap on its own, the switch pushed
		     Settings onto a line by itself. -->
		<nav class="switch" aria-label="View">
			{#each views as view (view.href)}
				<a
					class="view"
					class:current={here === view.href}
					href={view.href}
					aria-current={here === view.href ? 'page' : undefined}>{view.label}</a
				>
			{/each}
		</nav>

		<!-- The visible half of Cmd+K. The shortcut itself lives with the palette,
		     because it also has to work on the routes that have no header. -->
		<button
			type="button"
			class="view search"
			aria-keyshortcuts="Meta+K Control+K"
			onclick={openPalette}
		>
			Search
			<kbd class="kbd">{isMac ? '⌘K' : 'Ctrl K'}</kbd>
		</button>

		<SettingsDialog />
	</div>
</header>

<style>
	.count-chip {
		padding: 0.125rem 0.5rem;
		border: 1px solid var(--line);
		border-radius: 999px;
		font-family: var(--font-data);
		font-size: var(--text-xs);
		color: var(--ink-dim);
	}

	/* The segmented track: one raised surface carrying every view, the current
	   segment filled with ink. The links inside stay transparent. */
	.switch {
		display: flex;
		flex-basis: 100%;
		/* At 200 percent text zoom three labels are wider than a phone; wrapping
		   them keeps the document from scrolling sideways. */
		flex-wrap: wrap;
		gap: 2px;
		padding: 2px;
		background: var(--surface);
		border: 1px solid var(--line);
		border-radius: var(--radius);
	}

	@media (min-width: 640px) {
		.switch {
			flex-basis: auto;
		}
	}

	.view {
		display: inline-flex;
		align-items: center;
		min-block-size: 2.75rem;
		padding-inline: 0.75rem;
		border-radius: calc(var(--radius) - 2px);
		background: transparent;
		font-family: inherit;
		font-size: var(--text-sm);
		color: var(--ink-dim);
		text-decoration: none;
	}

	.view.current {
		background: var(--ink);
		color: var(--bg);
		font-weight: 600;
	}

	.view:focus-visible {
		outline: 2px solid var(--ink);
		outline-offset: 2px;
	}

	/* The search trigger shares the switch height and carries its own field
	   edge, so it reads as a search box that happens to be a button. */
	.search {
		gap: 0.5rem;
		border: 1px solid var(--line);
		border-radius: var(--radius);
		background: var(--surface);
		cursor: pointer;
	}

	.kbd {
		padding-inline: 0.375rem;
		border: 1px solid var(--line);
		border-radius: 999px;
		font-family: var(--font-data);
		font-size: var(--text-xs);
		line-height: 1.4;
		color: var(--ink-dim);
	}
</style>
