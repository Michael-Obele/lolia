<script lang="ts">
	import { goto } from '$app/navigation';
	import { untrack } from 'svelte';
	import { tray } from '#lib/components/compare/tray.svelte.ts';
	import { humanCategory } from '#lib/components/table/model.ts';
	import { getDetail } from '#lib/data/details.ts';
	import type { ElementCore, ElementDetail } from '#lib/data/types.ts';
	import { categoryVar } from '#lib/design/category.ts';
	import {
		NOT_KNOWN,
		decimal,
		densityUnit,
		formatKelvin,
		formatMass,
		formatPicometres,
		formatPlain,
		notKnownTitle
	} from '#lib/format/units.ts';
	import { takeOrigin, travel } from '#lib/motion/flip.ts';
	import { motionOk } from '#lib/motion/reduced.ts';
	import { stagger } from '#lib/motion/stagger.ts';
	import { palette } from '#lib/search/palette.svelte.ts';
	import ScrollArea from '#lib/components/ui/scroll-area/scroll-area.svelte';
	import ElementImage from './ElementImage.svelte';
	import ShellDiagram from './ShellDiagram.svelte';
	import Stat from './Stat.svelte';

	// Core on the way in, detail underneath: the panel paints its name and its
	// numbers the moment a cell is pressed, and the rest fills in when the detail
	// chunk lands. Nothing here is a spinner.
	let { element }: { element: ElementCore } = $props();

	// The other half of the payload. `null` means "not here yet", not "unknown":
	// a field the data genuinely lacks is a null *inside* the loaded object.
	//
	// The symbol travels with the object because a selection change must never show
	// the previous element's numbers, not even for the frame before the new half
	// resolves — a panel that flashes somebody else's melting point is worse than
	// one that fills in.
	let held = $state<{ symbol: string; detail: ElementDetail | null }>({
		symbol: '',
		detail: null
	});

	const detail = $derived(held.symbol === element.symbol ? held.detail : null);

	$effect(() => {
		const symbol = element.symbol;
		let live = true;

		void getDetail(symbol).then((found) => {
			if (live) held = { symbol, detail: found };
		});

		return () => {
			live = false;
		};
	});

	let header: HTMLElement | undefined = $state();
	let heading: HTMLHeadingElement | undefined = $state();

	// Measured on the cell at pointer down, on a wide screen, with motion welcome.
	// Present means this panel was opened by a pointer, so a ghost is the honest
	// way in; absent means keyboard or touch, where the fade is.
	const origin = takeOrigin();
	const enter = origin ? 'ghost' : motionOk() ? 'fade' : null;

	// The panel is not shown until the wash has landed. It never animates itself.
	let shown = $state(origin === null);
	let travelled = false;

	$effect(() => {
		if (travelled || !origin || !header) return;
		travelled = true;
		travel(origin, header, () => (shown = true));
	});

	// The panel is not a dialog: nothing is trapped, the close control is a real
	// link back to the table, and Escape does what the link does. The listener is
	// attached by hand because `svelte:window` did not receive a trusted Escape
	// here, and a key that sometimes does nothing is worse than four extra lines.
	$effect(() => {
		const onkeydown = (event: KeyboardEvent) => {
			// bits-ui cancels its own Escape but never stops propagation, so without
			// this guard Escape in the palette also threw the reader back to `/`.
			if (event.key !== 'Escape' || event.defaultPrevented || palette.open) return;
			goto('/');
		};
		window.addEventListener('keydown', onkeydown);
		return () => window.removeEventListener('keydown', onkeydown);
	});

	// Opening the panel moves focus to its heading, so a keyboard Enter on a cell
	// lands somewhere with a name instead of back at the top of the document.
	// Waiting for `shown` keeps the ghost path from aiming focus at a heading that
	// is still invisible, and `preventScroll` keeps the page behind it still.
	$effect(() => {
		if (shown && element.symbol && heading) heading.focus({ preventScroll: true });
	});

	const configuration = $derived(
		detail?.electronConfigurationSemantic ?? detail?.electronConfiguration ?? null
	);

	// The element whose numbers were on screen a moment ago. The `{#key}` below
	// remounts the groups on every selection, so a tweened row cannot remember its
	// own last value; this is where that memory lives. `$effect.pre` because the old
	// value has to be in place before the new one renders — and the read in the body
	// is the subscription, so the teardown runs once per selection.
	//
	// Only the two fields that tween are kept: the atomic number is core, and the
	// mass is read untracked at teardown so the detail arriving for the *new*
	// element cannot overwrite the memory of the old one.
	let previous = $state<{ number: number; mass: number | null } | null>(null);

	$effect.pre(() => {
		const number = element.number;
		return () => {
			previous = { number, mass: untrack(() => detail?.mass ?? null) };
		};
	});

	const ionization = $derived(
		detail?.ionizationEnergies.length
			? detail.ionizationEnergies.map((value) => decimal(value, 3)).join(', ')
			: null
	);

	// `unknown` is the data saying it does not know, which is a null in the UI.
	const phase = $derived(element.phase === 'unknown' ? null : element.phase);

	const radii = $derived([
		{ label: 'empirical radius', value: detail?.radii.empirical ?? null },
		{ label: 'calculated radius', value: detail?.radii.calculated ?? null },
		{ label: 'van der Waals radius', value: detail?.radii.vanDerWaals ?? null },
		{ label: 'covalent radius, single bond', value: detail?.radii.covalentSingle ?? null },
		{ label: 'covalent radius, triple bond', value: detail?.radii.covalentTriple ?? null },
		{ label: 'metallic radius', value: detail?.radii.metallic ?? null }
	]);

	// The tray is capped at four, so this is a toggle rather than an add that can
	// only refuse. The rect is measured on press, never during the flight.
	let compareButton: HTMLButtonElement | undefined = $state();
	const inTray = $derived(tray.has(element.symbol));

	function compare() {
		const rect = compareButton?.getBoundingClientRect();
		const colour = categoryVar(element.category);
		tray.toggle(element.symbol, rect ? { rect, colour } : undefined);
	}
</script>

<!-- Named for the element, not for the component: a screen reader user hears
     "Iron, symbol Fe" when the panel opens. -->
<section
	class="panel"
	class:shown
	data-enter={enter}
	style:--cat={categoryVar(element.category)}
	aria-label="{element.name}, symbol {element.symbol}"
>
	<header class="head" bind:this={header}>
		<div class="ident">
			<p class="index">{element.number}</p>
			<p class="symbol">{element.symbol}</p>
		</div>
		<div class="titles">
			<h2 class="name" tabindex="-1" bind:this={heading}>{element.name}</h2>
			<p class="category">{humanCategory(element.category)}</p>
		</div>
		<a class="close" href="/">Close</a>
	</header>

	<!-- One control, and it says which side of the toggle it is on with a glyph as
	     well as a fill, so the state is not colour alone. -->
	<button
		type="button"
		class="compare"
		bind:this={compareButton}
		aria-pressed={inTray}
		onclick={compare}
	>
		<span aria-hidden="true">{inTray ? '✓' : '+'}</span>
		Compare
	</button>

	<!-- The panel's only scroll region, in the sheet and beside the table alike. Its
	     viewport contains the overscroll, so reading the panel never moves the
	     table behind it and never starts a sheet drag. -->
	<ScrollArea
		class="min-h-0 flex-1"
		viewportClass="px-4 pt-3 pb-4 {motionOk() ? 'groups-swap' : ''}"
	>
		<!-- Keyed by the symbol, so a change of selection remounts the groups and
		     the staggered swap replays; the block stays at one indent depth so the
		     diff of adding it is two lines rather than ninety. -->
		{#key element.symbol}
		<section class="group" style:--delay={stagger(0, 'content')}>
			<h3 class="legend">photo</h3>
			<ElementImage {element} image={detail?.image ?? null} />
		</section>

		<section class="group" style:--delay={stagger(1, 'content')}>
			<h3 class="legend">identity</h3>
			<dl>
				<!-- Rounded before it is printed: a tween carries a fraction, and an atomic
				     number never shows one. The mass keeps the three decimals its formatter
				     quotes. -->
				<Stat
					label="atomic number"
					number={element.number}
					from={previous?.number}
					format={(value) => formatPlain(Math.round(value))}
				/>
				<Stat label="category" value={humanCategory(element.category)} />
				<Stat label="block" value={element.block} />
				<Stat label="group" value={formatPlain(element.group)} />
				<Stat label="period" value={formatPlain(element.period)} />
				<Stat label="phase" value={phase} />
			</dl>
		</section>

		<section class="group" style:--delay={stagger(2, 'content')}>
			<h3 class="legend">physical</h3>
			<dl>
				<Stat
					label="atomic mass"
					number={detail?.mass ?? null}
					from={previous?.mass}
					format={formatMass}
					unit="u"
				/>
				<Stat
					label="density"
					value={formatPlain(detail?.density?.value ?? null)}
					unit={densityUnit(detail?.density?.unit ?? null)}
				/>
				<Stat label="melting point" value={formatKelvin(detail?.meltingPoint ?? null)} />
				<Stat label="boiling point" value={formatKelvin(detail?.boilingPoint ?? null)} />
				<Stat label="electronegativity" value={formatPlain(detail?.electronegativity ?? null)} />
				<Stat label="electron affinity" value={formatPlain(detail?.electronAffinity ?? null)} />
			</dl>
		</section>

		<section class="group" style:--delay={stagger(3, 'content')}>
			<h3 class="legend">atomic</h3>
			<dl>
				<Stat
					label="electrons per shell"
					value={detail?.shells.length ? detail.shells.join(', ') : null}
				/>
				<Stat label="electron configuration" value={configuration} />
				<Stat label="ionization energies" value={ionization} />
				{#each radii as row (row.label)}
					<Stat label={row.label} value={formatPicometres(row.value)} />
				{/each}
			</dl>
			<!-- The diagram needs the shells, so it exists only once they do: an empty
			     ring set would draw a nucleus with nothing around it. -->
			{#if detail}
				<ShellDiagram shells={detail.shells} symbol={element.symbol} name={element.name} />
			{/if}
		</section>

		<section class="group" style:--delay={stagger(4, 'content')}>
			<h3 class="legend">history</h3>
			<dl>
				<Stat label="discovered by" value={detail?.discoveredBy ?? null} />
				<Stat label="named by" value={detail?.namedBy ?? null} />
				<div class="source-row">
					<dt>source</dt>
					<dd>
						{#if detail?.source}
							<a href={detail.source}>Wikipedia</a>
						{:else}
							<span class="empty" title={notKnownTitle('source')}>{NOT_KNOWN}</span>
						{/if}
					</dd>
				</div>
			</dl>
		</section>

		<section class="group" style:--delay={stagger(5, 'content')}>
			{#if detail?.summary}
				<p class="summary">{detail.summary}</p>
			{:else}
				<p class="summary empty" title={notKnownTitle('summary')}>{NOT_KNOWN}</p>
			{/if}
			<!-- The licence lives on /about; repeating it here would be the third copy. -->
			<p class="attrib"><a href="/about">Attribution</a></p>
		</section>
		{/key}
	</ScrollArea>
</section>

<style>
	/*
	 * Placement belongs to whoever holds the panel: on a phone that is the sheet,
	 * above the breakpoint it is the grid column beside the table. The panel
	 * itself is only a column that fills its box, so neither side has to know
	 * about the other's positioning.
	 */
	.panel {
		display: flex;
		flex-direction: column;
		/* The flex remainder, not 100%: a percentage height resolved a few pixels
		   taller than the sheet's content box and pushed the last line into the
		   safe-area padding. */
		flex: 1 1 auto;
		min-block-size: 0;
		/* At the lowest snap on a short phone the scroller cannot shrink past its
		   own 28 px of padding, so it overhangs by a few pixels. Clip it: the sheet
		   keeps the home bar clear and the scroll area ends at the inset. */
		overflow: hidden;
		background: var(--surface-raised);
	}

	/* The panel never animates: it arrives. On a pointer the ghost has just
	   travelled into this header and the panel is simply there; from a keyboard
	   there is no rectangle to come from, so the panel is the moving thing and it
	   fades. Nothing is ever half-readable between the two states. */
	.panel[data-enter='fade'] {
		animation: panel-in var(--dur-fast) var(--ease-out) both;
	}

	.panel[data-enter='ghost']:not(.shown) {
		visibility: hidden;
	}

	@keyframes panel-in {
		from {
			opacity: 0;
		}
		to {
			opacity: 1;
		}
	}

	@media (min-width: 720px) {
		.panel {
			position: sticky;
			inset-block: 1rem auto;
			inset-inline: auto;
			/* A definite width, not a percentage: the panel sits in an `auto` grid
			   track, and a percentage there makes the track size to the prose. */
			inline-size: 20rem;
			max-inline-size: 100%;
			block-size: auto;
			max-block-size: calc(100dvh - 2rem);
			border: 1px solid var(--line);
			border-radius: var(--radius);
		}
	}

	.head {
		display: flex;
		flex-wrap: wrap;
		align-items: flex-start;
		gap: 0.5rem 0.75rem;
		padding: 0.25rem 1rem 0.75rem;
		background: linear-gradient(
			to bottom,
			color-mix(in oklab, var(--cat) 38%, var(--surface-raised)),
			var(--surface-raised) 55%
		);
		border-block-end: 1px solid var(--line);
	}

	.ident {
		text-align: center;
	}

	.index,
	.symbol {
		font-family: var(--font-data);
		font-variant-numeric: tabular-nums;
	}

	.index {
		font-size: var(--text-xs);
		color: var(--ink-dim);
	}

	.symbol {
		font-family: var(--font-display);
		font-size: var(--text-3xl);
		font-weight: 700;
		line-height: 1;
		color: color-mix(in oklab, var(--cat) 60%, var(--ink));
	}

	.titles {
		flex: 1 1 8rem;
		min-inline-size: 0;
	}

	.name {
		font-family: var(--font-display);
		font-size: var(--text-2xl);
		font-weight: 600;
		line-height: 1.1;
		overflow-wrap: break-word;
	}

	.name:focus-visible {
		outline: 2px solid var(--cat);
		outline-offset: 2px;
	}

	.category {
		display: inline-block;
		padding: 0.125rem 0.5rem;
		border-radius: 999px;
		background: color-mix(in oklab, var(--cat) 38%, var(--surface));
		color: var(--ink);
		font-size: var(--text-xs);
		font-weight: 600;
	}

	.close {
		display: grid;
		place-items: center;
		min-block-size: 2.75rem;
		min-inline-size: 2.75rem;
		border: 1px solid var(--line);
		border-radius: var(--radius);
		color: var(--ink);
		font-size: var(--text-sm);
		text-decoration: none;
	}

	/* Below the breakpoint the sheet's handle owns the only close control, so the
	   panel does not repeat it. */
	@media (max-width: 719.98px) {
		.close {
			display: none;
		}
	}

	.close:focus-visible {
		outline: 2px solid var(--ink);
		outline-offset: 2px;
	}

	.compare {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 0.375rem;
		min-block-size: 2.75rem;
		margin: 0.5rem 1rem;
		border: 1px solid var(--line);
		border-radius: var(--radius);
		background: none;
		color: var(--ink);
		font-size: var(--text-sm);
	}

	.compare[aria-pressed='true'] {
		border-color: var(--ink);
		background: var(--surface);
		font-weight: 600;
	}

	.compare:focus-visible {
		outline: 2px solid var(--ink);
		outline-offset: 2px;
	}

	dl {
		margin: 0;
	}

	.source-row {
		display: flex;
		flex-wrap: wrap;
		align-items: baseline;
		justify-content: space-between;
		gap: 0 0.75rem;
	}

	.source-row dt {
		flex: 0 1 auto;
		min-inline-size: 0;
		color: var(--ink-dim);
		font-size: var(--text-sm);
	}

	.source-row dd {
		flex: 1 1 auto;
		min-inline-size: min-content;
		margin: 0;
		font-size: var(--text-sm);
		text-align: end;
		overflow-wrap: break-word;
	}

	.group + .group {
		margin-block-start: 1rem;
		padding-block-start: 1rem;
		border-block-start: 1px solid var(--line);
	}

	/* A new selection swaps the contents, it never replaces them in one frame:
	   each group fades up 20 ms after the one above it, capped so a longer panel
	   does not grow a longer wait. The hook sits on the scroll viewport, which
	   bits-ui renders, so it is reached by name. */
	:global(.groups-swap) .group {
		animation: group-in var(--dur-fast) var(--ease-out) var(--delay) both;
	}

	@keyframes group-in {
		from {
			opacity: 0;
			transform: translateY(0.5rem);
		}
		to {
			opacity: 1;
			transform: none;
		}
	}

	.legend {
		font-size: var(--text-xs);
		letter-spacing: 0.08em;
		text-transform: uppercase;
		color: var(--ink-dim);
		margin-block-end: 0.375rem;
	}

	.legend::before {
		content: '';
		display: inline-block;
		inline-size: 1.5rem;
		block-size: 2px;
		background: var(--cat);
		margin-inline-end: 0.5rem;
		vertical-align: middle;
	}

	.summary {
		font-family: var(--font-prose);
		font-size: var(--text-base);
		line-height: 1.55;
	}

	.attrib {
		margin-block-start: 0.5rem;
		font-size: var(--text-sm);
	}

	.empty {
		color: var(--ink-dim);
	}

	a {
		color: var(--ink);
	}
</style>
