<script lang="ts">
	import type { ElementCore } from '#lib/data/types.ts';
	import { categoryVar } from '#lib/design/category.ts';
	import { humanCategory } from './model.ts';

	// The featured-element tile: an enlarged second reading of the cell anatomy,
	// living in the empty tracks at the top middle of the grid. Decorative by
	// contract — the cells themselves remain the accessible path, so the root
	// is aria-hidden and takes no pointer events.
	let { element }: { element: ElementCore } = $props();

	const meta = $derived(
		[
			element.block ? element.block + ' block' : null,
			element.group !== null ? 'group ' + element.group : null,
			element.period !== null ? 'period ' + element.period : null
		]
			.filter((part) => part !== null)
			.join(' · ')
	);
</script>

<div class="gap-tile" aria-hidden="true" style:--cat={categoryVar(element.category)}>
	<div class="leading">
		<span class="number">{element.number}</span>
		<span class="symbol text-display">{element.symbol}</span>
	</div>
	<div class="details">
		<span class="name">{element.name}</span>
		<span class="chip">{humanCategory(element.category)}</span>
		{#if meta}
			<span class="meta">{meta}</span>
		{/if}
	</div>
</div>

<style>
	/* The empty middle of periods 1 to 3: data columns 3 to 12 (grid tracks 4
	   to 13, past the rail track) and data rows 1 to 3 (grid tracks 2 to 4,
	   past the group rail row). No cell track moves for this tile. */
	.gap-tile {
		grid-column: 4 / 14;
		grid-row: 2 / 5;
		pointer-events: none;
		display: flex;
		align-items: center;
		gap: 1rem;
		padding: 1rem;
		overflow: hidden;
		border-radius: var(--radius);
		border: 1px solid color-mix(in oklab, var(--cat) 40%, transparent);
		background: color-mix(in oklab, var(--cat) 16%, var(--surface));
		color: var(--ink);
	}

	.leading {
		display: flex;
		flex-direction: column;
		align-items: flex-start;
		gap: 0.25rem;
	}

	.details {
		display: flex;
		flex-direction: column;
		align-items: flex-start;
		gap: 0.375rem;
		padding-block-start: 0.25rem;
	}

	/* Ink, not ink-dim: ink-dim falls under the contrast floor on this tint in
	   the dark theme, so the small print here steps up like the cell does. */
	.number,
	.meta {
		font-family: var(--font-data);
		font-size: var(--text-xs);
		color: var(--ink);
	}

	.symbol {
		font-family: var(--font-display);
		font-weight: 700;
		line-height: 1;
		color: color-mix(in oklab, var(--cat) 70%, var(--ink));
	}

	.name {
		font-family: var(--font-display);
		font-size: var(--text-xl);
		font-weight: 600;
		line-height: 1.15;
	}

	/* The wash percentage the contrast gate cleared for ink text in both
	   themes, so the chip fill reads full-strength without failing the floor. */
	.chip {
		padding: 0.125rem 0.5rem;
		border-radius: 999px;
		background: color-mix(in oklab, var(--cat) 38%, var(--surface));
		color: var(--ink);
		font-family: var(--font-display);
		font-size: var(--text-xs);
		font-weight: 600;
	}

	/* Pan-first below this width: the tile stands down rather than squeezing
	   the tracks it borrows. Paper gets the cells, not the decoration. */
	@media (max-width: 719.98px) {
		.gap-tile {
			display: none;
		}
	}

	@media print {
		.gap-tile {
			display: none;
		}
	}
</style>
