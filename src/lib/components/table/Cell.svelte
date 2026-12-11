<script lang="ts">
	import type { ElementCore } from '#lib/data/types.ts';
	import { categoryVar } from '#lib/design/category.ts';
	import { stagger } from '#lib/motion/stagger.ts';
	import { humanCategory } from './model.ts';

	// A cell prints eight fields and owns none of the payload's detail half.
	let {
		element,
		tabindex = -1,
		selected = false,
		dimmed = false
	}: {
		element: ElementCore;
		tabindex?: number;
		selected?: boolean;
		dimmed?: boolean;
	} = $props();

	// Tint percentages chosen by the contrast gate as conservative values:
	// computed for every hue in both themes and both mixing methods, with
	// ink and ink-dim both clearing the floor on the tint.
	const TINT_REST = 12;
	const TINT_HOVER = TINT_REST + 16;
	const TINT_SELECTED = 38;

	// The one string a screen reader hears per cell. The visible text is
	// aria-hidden so the name is not announced twice.
	const label = $derived(
		element.name +
			', symbol ' +
			element.symbol +
			', atomic number ' +
			element.number +
			', ' +
			humanCategory(element.category)
	);

	// Ignition runs hydrogen outward, in atomic number order, whatever the grid
	// position is. The wait is capped, so element 119 never extends the show.
	const delay = stagger(element.number - 1, 'ignition');
</script>

<a
	href="/element/{element.symbol}"
	{tabindex}
	aria-label={label}
	data-symbol={element.symbol}
	data-category={element.category}
	data-group={element.group}
	data-period={element.period}
	data-row={element.position.y}
	data-selected={selected ? 'true' : undefined}
	style:grid-column={element.position.x}
	style:grid-row={element.position.y}
	style:--cat={categoryVar(element.category)}
	style:--tint-rest={'color-mix(in oklab, var(--cat) ' + TINT_REST + '%, var(--surface))'}
	style:--tint-hover={'color-mix(in oklab, var(--cat) ' + TINT_HOVER + '%, var(--surface))'}
	style:--tint-selected={
		'color-mix(in oklab, var(--cat) ' + TINT_SELECTED + '%, var(--surface))'
	}
	style:--delay={delay}
	class="cell"
	class:selected
	class:dimmed
>
	<span aria-hidden="true" class="stack">
		<span class="number">{element.number}</span>
		<span class="symbol">{element.symbol}</span>
		<span class="name">{element.name}</span>
		<span class="block">{element.block ?? '—'}</span>
	</span>
	<span class="band" aria-hidden="true"></span>
</a>

<style>
	.cell {
		position: relative;
		display: flex;
		flex-direction: column;
		min-block-size: 2.75rem;
		overflow: hidden;
		border-radius: var(--radius);
		border: 1px solid color-mix(in oklab, var(--cat) 35%, transparent);
		border-inline-start: 3px solid var(--cat);
		background: var(--tint-rest);
		color: var(--ink);
		text-decoration: none;
		/* Press uses the instant token, hover the fast one, and the rail dim the
		   base one: the interactions a hand repeats hundreds of times stay inside
		   the motion budget. No duration is written here. */
		transition:
			transform var(--dur-instant) var(--ease-out),
			background-color var(--dur-fast) var(--ease-out),
			border-inline-start-color var(--dur-fast) var(--ease-out),
			opacity var(--dur-base) var(--ease-out);
	}

	/* The saturated bottom band: graphic, never text, so no contrast gate
	   applies to it. Reserved space in the stack padding keeps it clear of the
	   block letter. */
	.band {
		position: absolute;
		inset-inline: 0;
		inset-block-end: 0;
		block-size: 4px;
		background: color-mix(in oklab, var(--cat) 82%, var(--ink));
	}

	/* Touch press. Declared before the hover block so that on a hover-capable
	   pointer the pair below wins and the press does not drop the lift. */
	.cell:active {
		transform: scale(0.97);
	}

	/* Pointer only: on touch the lift would stick until the next tap. The
	   dimmed small print steps up to ink here, where the deeper hover tint
	   would take ink-dim under the contrast floor. */
	@media (hover: hover) {
		.cell:hover {
			transform: translateY(-2px);
			background: var(--tint-hover);
			border-inline-start-color: color-mix(in oklab, var(--cat) 72%, var(--ink));
		}

		.cell:hover .number,
		.cell:hover .block {
			color: var(--ink);
		}

		.cell:active {
			transform: translateY(-2px) scale(0.97);
		}
	}

	/* A reader who asked for more contrast gets an edge on every cell, not just the
	   category bar on one side. Inset so the table's tracks do not move. */
	@media (prefers-contrast: more) {
		.cell {
			outline: 2px solid var(--ink-dim);
			outline-offset: -2px;
		}
	}

	/* The ring is never removed, only ever drawn on keyboard focus. */
	.cell:focus-visible {
		outline: 2px solid var(--ink);
		outline-offset: 2px;
		background: var(--tint-hover);
	}

	.cell:focus-visible .number,
	.cell:focus-visible .block {
		color: var(--ink);
	}

	/* Dimmed by the legend filter: still a link, and the pill states the
	   filter in words, so the dim is never the only channel. */
	.cell.dimmed {
		opacity: 0.25;
	}

	/* Selected: the wash replaces the rest tint and the bottom band gives way
	   to the full-width bar across the top edge. Small print steps up to ink
	   for the same contrast reason as hover. Declared after hover so the wash
	   holds while the open element is hovered or focused. */
	.cell.selected {
		background: var(--tint-selected);
	}

	.cell.selected::before {
		content: '';
		position: absolute;
		inset-inline: 0;
		inset-block-start: 0;
		block-size: 3px;
		background: var(--cat);
	}

	.cell.selected .band {
		display: none;
	}

	.cell.selected .number,
	.cell.selected .block {
		color: var(--ink);
	}

	.stack {
		flex: 1 1 auto;
		display: flex;
		flex-direction: column;
		align-items: stretch;
		padding: 0.1875rem 0.25rem calc(0.1875rem + 4px) 0.3125rem;
		line-height: 1.15;
		text-align: start;
	}

	.number,
	.block {
		font-family: var(--font-data);
		font-size: 0.625rem;
		color: var(--ink-dim);
	}

	/* Pushed to the foot of a stretched cell, inline-end, above the band. */
	.block {
		margin-block-start: auto;
		align-self: flex-end;
	}

	.symbol {
		font-family: var(--font-display);
		font-size: var(--text-lg);
		font-weight: 700;
	}

	/* ponytail: the type scale stops at --text-xs, so the cell name takes a step
	   below it by hand. Swap for a token when the scale grows one. */
	.name {
		font-size: 0.625rem;
		letter-spacing: -0.01em;
		color: var(--ink);
		overflow: hidden;
		text-overflow: ellipsis;
		white-space: nowrap;
	}

	/* Below this viewport width the tracks are too narrow for a full name, and
	   an ellipsis on every second cell reads as damage. The symbol, number and
	   category edge still identify the cell; the name is in the aria-label and
	   the panel. Print keeps names: an A4 landscape sheet is wider than this
	   in CSS pixels, so the rule never fires on paper. */
	@media (max-width: 719.98px) {
		.name {
			display: none;
		}
	}
</style>
