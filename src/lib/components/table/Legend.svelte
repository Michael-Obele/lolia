<script lang="ts">
	import type { ElementCategory } from '#lib/data/types.ts';
	import { categoryVar } from '#lib/design/category.ts';
	import { humanCategory } from './model.ts';

	// Display order is geographic — the order a newcomer meets the categories
	// scanning the table left to right, series last. The model's derivation
	// order is untouched; this component sorts for display only.
	const DISPLAY_ORDER: ElementCategory[] = [
		'alkali-metal',
		'alkaline-earth-metal',
		'transition-metal',
		'post-transition-metal',
		'metalloid',
		'reactive-nonmetal',
		'noble-gas',
		'lanthanide',
		'actinide',
		'unknown'
	];

	let {
		categories,
		interactive = false,
		onFilter
	}: {
		categories: ElementCategory[];
		interactive?: boolean;
		onFilter?: (category: ElementCategory | null) => void;
	} = $props();

	const ordered = $derived([
		...DISPLAY_ORDER.filter((category) => categories.includes(category)),
		...categories.filter((category) => !DISPLAY_ORDER.includes(category))
	]);

	let active = $state<ElementCategory | null>(null);

	function toggle(category: ElementCategory) {
		const next = active === category ? null : category;
		active = next;
		onFilter?.(next);
	}
</script>

<ul class="legend">
	{#each ordered as category (category)}
		{#if interactive}
			<li>
				<button
					type="button"
					class="pill"
					class:active={active === category}
					style:--cat={categoryVar(category)}
					aria-pressed={active === category}
					onclick={() => toggle(category)}
				>
					<span class="swatch" aria-hidden="true"></span>
					<span>{humanCategory(category)}</span>
				</button>
			</li>
		{:else}
			<li class="entry" style:--cat={categoryVar(category)}>
				<span class="swatch" aria-hidden="true"></span>
				<span>{humanCategory(category)}</span>
			</li>
		{/if}
	{/each}
</ul>

<style>
	.legend {
		display: flex;
		flex-wrap: wrap;
		gap: 0.25rem 1.125rem;
		margin-block-start: 1rem;
		padding: 0;
		list-style: none;
		font-size: var(--text-sm);
		color: var(--ink-dim);
	}

	.entry,
	.pill {
		display: flex;
		align-items: center;
		gap: 0.375rem;
	}

	.pill {
		padding: 0.25rem 0.5rem;
		border: 1px solid transparent;
		border-radius: var(--radius);
		background: transparent;
		color: inherit;
		font: inherit;
		cursor: pointer;
		transition:
			border-color var(--dur-fast) var(--ease-out),
			background-color var(--dur-fast) var(--ease-out),
			color var(--dur-fast) var(--ease-out);
	}

	.pill:hover {
		border-color: var(--line);
	}

	/* Pressed is stated in ink border, fill and text weight, never colour
	   alone: the swatch already spends the category hue. */
	.pill.active {
		border-color: var(--ink);
		background: var(--surface);
		color: var(--ink);
		font-weight: 600;
	}

	.pill:focus-visible {
		outline: 2px solid var(--ink);
		outline-offset: 2px;
	}

	.swatch {
		flex: none;
		inline-size: 0.75rem;
		block-size: 0.75rem;
		border-radius: 4px;
		border: 2px solid var(--cat);
		background: color-mix(in oklab, var(--cat) 45%, var(--surface));
	}
</style>
