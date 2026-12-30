<script lang="ts">
	import { onMount, onDestroy } from 'svelte';
	import { fly } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';

	export interface ChartBar {
		axisLabel: string;
		tooltipLabel: string;
		count: number;
		pct: number;
	}

	export interface StorySlide {
		id: string;
		theme: 'purple' | 'cyber' | 'amber' | 'emerald' | 'crimson' | 'indigo';
		eyebrow?: string;
		title: string;
		subtitle?: string;
		stat?: string | number;
		statLabel?: string;
		items?: { label: string; value: string | number }[];
		chips?: { label: string; value: string | number }[];
		notice?: string;
		barChart?: {
			ariaLabel: string;
			compact?: boolean;
			bars: ChartBar[];
		};
	}

	let {
		badge,
		slides,
		resetKey,
		duration = 6500,
		activeTheme = $bindable('purple'),
		onClose
	}: {
		badge: string;
		slides: StorySlide[];
		resetKey?: string | number;
		duration?: number;
		activeTheme?: StorySlide['theme'];
		onClose?: () => void;
	} = $props();

	let currentIndex = $state(0);
	let progress = $state(0);
	let isPaused = $state(false);
	let direction = $state(1);

	let hoveredBarIndex = $state<number | null>(null);

	function fitStatText(node: HTMLElement, _text: string | number) {
		function fit() {
			const parent = node.parentElement;
			if (!parent) return;
			node.style.fontSize = '';
			const style = getComputedStyle(parent);
			const paddingX = parseFloat(style.paddingLeft) + parseFloat(style.paddingRight);
			const maxWidth = parent.clientWidth - paddingX;
			if (maxWidth <= 0 || node.scrollWidth <= maxWidth) return;

			const baseSize = parseFloat(getComputedStyle(node).fontSize);
			const scaled = Math.max(16, Math.floor((baseSize * (maxWidth / node.scrollWidth)) * 10) / 10);
			node.style.fontSize = `${scaled}px`;
		}

		fit();
		const observer = new ResizeObserver(fit);
		if (node.parentElement) observer.observe(node.parentElement);

		return {
			update() {
				fit();
			},
			destroy() {
				observer.disconnect();
			}
		};
	}

	const TICK_INTERVAL = 50;
	let timer: ReturnType<typeof setInterval> | null = null;

	$effect(() => {
		resetKey;
		currentIndex = 0;
		progress = 0;
		isPaused = false;
	});

	let currentSlide = $derived(slides[currentIndex] ?? slides[0]);

	function nextSlide() {
		if (currentIndex < slides.length - 1) {
			direction = 1;
			currentIndex++;
			progress = 0;
		} else {
			isPaused = true;
			progress = 100;
		}
	}

	function prevSlide() {
		if (progress > 15) {
			progress = 0;
			return;
		}
		if (currentIndex > 0) {
			direction = -1;
			currentIndex--;
			progress = 0;
		}
	}

	function goToSlide(index: number) {
		direction = index >= currentIndex ? 1 : -1;
		currentIndex = index;
		progress = 0;
		isPaused = false;
	}

	function handleKeydown(e: KeyboardEvent) {
		if (e.target instanceof HTMLInputElement || e.target instanceof HTMLTextAreaElement) return;

		if (e.key === 'ArrowRight' || e.key === ' ') {
			e.preventDefault();
			nextSlide();
		} else if (e.key === 'ArrowLeft') {
			e.preventDefault();
			prevSlide();
		} else if (e.key === 'Escape' && onClose) {
			onClose();
		}
	}

	$effect(() => {
		currentIndex;
		hoveredBarIndex = null;

		if (currentSlide?.theme) {
			activeTheme = currentSlide.theme;
		}
	});

	onMount(() => {
		window.addEventListener('keydown', handleKeydown);
		timer = setInterval(() => {
			if (isPaused) return;
			progress += (TICK_INTERVAL / duration) * 100;
			if (progress >= 100) nextSlide();
		}, TICK_INTERVAL);
	});

	onDestroy(() => {
		window.removeEventListener('keydown', handleKeydown);
		if (timer) clearInterval(timer);
	});
</script>

{#if currentSlide}
	<div
		class="recap-slideshow theme-{currentSlide.theme}"
		role="region"
		aria-label="{badge} Slideshow"
	>
		<div class="progress-header">
			<div class="progress-bars">
				{#each slides as slide, i (slide.id)}
					<button
						type="button"
						class="progress-track"
						aria-label="Go to slide {i + 1}"
						onclick={() => goToSlide(i)}
					>
						<div
							class="progress-fill"
							style:width={i < currentIndex ? '100%' : i === currentIndex ? `${progress}%` : '0%'}
						></div>
					</button>
				{/each}
			</div>

			<div class="controls-bar">
				<span class="user-badge">{badge}</span>
				<div class="control-buttons">
					<button
						type="button"
						class="icon-btn"
						onclick={() => (isPaused = !isPaused)}
						title={isPaused ? 'Play' : 'Pause'}
					>
						{isPaused ? '▶' : '❚❚'}
					</button>
					{#if onClose}
						<button type="button" class="icon-btn" onclick={onClose} title="Close"> ✕ </button>
					{/if}
				</div>
			</div>
		</div>

		<!-- svelte-ignore a11y_click_events_have_key_events -->
		<div
			class="slide-viewport"
			role="button"
			tabindex="-1"
			aria-label="Navigate slides"
			onclick={(e) => {
				const rect = e.currentTarget.getBoundingClientRect();
				const clickX = e.clientX - rect.left;
				if (clickX < rect.width * 0.35) {
					prevSlide();
				} else {
					nextSlide();
				}
			}}
			onmousedown={() => (isPaused = true)}
			onmouseup={() => (isPaused = false)}
		>
			{#key currentSlide.id}
				<div
					class="slide-card"
					in:fly={{ x: direction * 70, duration: 360, easing: cubicOut }}
					out:fly={{ x: direction * -70, duration: 360, easing: cubicOut }}
				>
					{#if currentSlide.eyebrow}
						<span class="slide-eyebrow">{currentSlide.eyebrow}</span>
					{/if}

					<h2 class="slide-title">{currentSlide.title}</h2>

					{#if currentSlide.subtitle}
						<p class="slide-subtitle">{currentSlide.subtitle}</p>
					{/if}

					{#if currentSlide.stat !== undefined}
						<div class="hero-stat">
							<span class="stat-value" use:fitStatText={currentSlide.stat}>{currentSlide.stat}</span>
							{#if currentSlide.statLabel}
								<span class="stat-label">{currentSlide.statLabel}</span>
							{/if}
						</div>
					{/if}

					{#if currentSlide.items && currentSlide.items.length > 0}
						<ul class="stat-list" class:dense={currentSlide.items.length > 5}>
							{#each currentSlide.items as item, idx}
								<li class="stat-item" style="--delay: {idx * 60}ms">
									<span class="item-label">{item.label}</span>
									<span class="item-value">{item.value}</span>
								</li>
							{/each}
						</ul>
					{/if}

					{#if currentSlide.chips && currentSlide.chips.length > 0}
						<div class="chip-grid">
							{#each currentSlide.chips as chip, idx}
								<div
									class="stat-chip"
									style="--delay: {(currentSlide.items?.length ?? 0) * 60 + idx * 50}ms"
								>
									<span class="chip-label">{chip.label}</span>
									<span class="chip-value">{chip.value}</span>
								</div>
							{/each}
						</div>
					{/if}

					{#if currentSlide.barChart && currentSlide.barChart.bars.length > 0}
						<!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
						<!-- svelte-ignore a11y_click_events_have_key_events -->
						<div
							class="mini-chart"
							class:compact={currentSlide.barChart.compact}
							role="group"
							aria-label={currentSlide.barChart.ariaLabel}
							onmouseleave={() => (hoveredBarIndex = null)}
							onmousedown={(e) => e.stopPropagation()}
							onmouseup={(e) => e.stopPropagation()}
							onclick={(e) => e.stopPropagation()}
						>
							{#each currentSlide.barChart.bars as bar, idx}
								{@const isHovered = hoveredBarIndex === idx}
								<button
									type="button"
									class="bar-col"
									class:active={isHovered}
									aria-label="{bar.tooltipLabel}: {bar.count.toLocaleString()}"
									onmouseenter={() => (hoveredBarIndex = idx)}
									onfocus={() => (hoveredBarIndex = idx)}
									onblur={() => (hoveredBarIndex = null)}
									onclick={(e) => {
										e.stopPropagation();
										hoveredBarIndex = isHovered ? null : idx;
									}}
								>
									{#if isHovered}
										<div class="bar-tooltip">
											<span class="tooltip-month">{bar.tooltipLabel}</span>
											<span class="tooltip-val">{bar.count.toLocaleString()}</span>
										</div>
									{/if}
									<div class="bar-track">
										<div
											class="bar-fill"
											style:height="{Math.max(bar.pct, bar.count > 0 ? 6 : 2)}%"
										></div>
									</div>
									<span class="bar-label">{bar.axisLabel}</span>
								</button>
							{/each}
						</div>
					{/if}
					{#if currentSlide.notice}
						<p class="slide-notice">{currentSlide.notice}</p>
					{/if}
				</div>
			{/key}
		</div>
	</div>
{/if}

<style lang="scss">
	.recap-slideshow {
		position: relative;
		width: 100%;
		max-width: 460px;
		height: 780px;
		max-height: 86vh;
		margin: 0 auto;
		border-radius: 24px;
		overflow: hidden;
		display: flex;
		flex-direction: column;
		color: #ffffff;
		box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.65);
		user-select: none;
		transition: background 0.55s ease;

		@media (max-width: 640px) {
			max-width: 100%;
			height: 100%;
			max-height: 100%;
			border-radius: 0;
			box-shadow: none;
		}

		&.theme-purple {
			background: linear-gradient(150deg, #581c87 0%, #1e1b4b 55%, #090d16 100%);
		}
		&.theme-cyber {
			background: linear-gradient(150deg, #0f766e 0%, #1e3a8a 55%, #090d16 100%);
		}
		&.theme-indigo {
			background: linear-gradient(150deg, #3730a3 0%, #311042 55%, #090d16 100%);
		}
		&.theme-amber {
			background: linear-gradient(150deg, #b45309 0%, #7c2d12 55%, #111827 100%);
		}
		&.theme-emerald {
			background: linear-gradient(150deg, #047857 0%, #064e3b 55%, #022c22 100%);
		}
		&.theme-crimson {
			background: linear-gradient(150deg, #be123c 0%, #4c0519 60%, #090d16 100%);
		}
	}

	.progress-header {
		position: relative;
		z-index: 20;
		padding: max(16px, env(safe-area-inset-top)) 16px 8px;
		background: linear-gradient(to bottom, rgba(0, 0, 0, 0.45), transparent);
	}

	.progress-bars {
		display: flex;
		gap: 5px;
		margin-bottom: 12px;

		.progress-track {
			flex: 1;
			height: 4px;
			background: rgba(255, 255, 255, 0.25);
			border-radius: 999px;
			overflow: hidden;
			border: none;
			padding: 0;
			cursor: pointer;

			.progress-fill {
				height: 100%;
				background: #ffffff;
				border-radius: 999px;
				transition: width 50ms linear;
			}
		}
	}

	.controls-bar {
		display: flex;
		justify-content: space-between;
		align-items: center;

		.user-badge {
			font-size: 0.82rem;
			font-weight: 700;
			letter-spacing: 0.05em;
			text-transform: uppercase;
			opacity: 0.9;
		}

		.control-buttons {
			display: flex;
			gap: 8px;
		}

		.icon-btn {
			background: rgba(255, 255, 255, 0.16);
			backdrop-filter: blur(6px);
			border: none;
			color: #fff;
			width: 30px;
			height: 30px;
			border-radius: 50%;
			cursor: pointer;
			display: grid;
			place-items: center;
			font-size: 0.78rem;
			transition: background 0.2s;

			&:hover {
				background: rgba(255, 255, 255, 0.32);
			}
		}
	}

	.slide-viewport {
		flex: 1;
		position: relative;
		overflow: hidden;
		z-index: 5;
		cursor: pointer;
	}

	.slide-card {
		position: absolute;
		inset: 0;
		display: flex;
		flex-direction: column;
		justify-content: center;
		gap: 16px;
		padding: 16px 26px 32px;
		text-align: center;
		will-change: transform, opacity;

		@media (max-width: 640px) {
			gap: 12px;
			padding: 12px 18px max(28px, env(safe-area-inset-bottom));
		}
	}

	.slide-eyebrow {
		font-size: 0.75rem;
		font-weight: 800;
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: #fde047;
	}

	.slide-title {
		font-size: 2.1rem;
		font-weight: 900;
		line-height: 1.12;
		letter-spacing: -0.02em;
		margin: 0;
	}

	.slide-subtitle {
		font-size: 1rem;
		line-height: 1.45;
		color: rgba(255, 255, 255, 0.82);
		margin: 0;
	}

	.slide-notice {
		font-size: 0.78rem;
		line-height: 1.35;
		color: rgba(255, 255, 255, 0.72);
		background: rgba(0, 0, 0, 0.25);
		border: 1px solid rgba(255, 255, 255, 0.12);
		border-radius: 10px;
		padding: 8px 12px;
		margin: 0;
	}

	.hero-stat {
		margin: 4px 0;
		padding: 20px 16px;
		background: rgba(255, 255, 255, 0.1);
		backdrop-filter: blur(12px);
		border: 1px solid rgba(255, 255, 255, 0.18);
		border-radius: 18px;
		display: flex;
		flex-direction: column;
		gap: 6px;

		.stat-value {
			font-size: clamp(2.1rem, 8vw, 3rem);
			font-weight: 900;
			line-height: 1.05;
			white-space: nowrap;
			overflow: hidden;
			text-overflow: ellipsis;
			max-width: 100%;
			background: linear-gradient(to right, #ffffff, #e2e8f0);
			-webkit-background-clip: text;
			background-clip: text;
			-webkit-text-fill-color: transparent;
		}

		.stat-label {
			font-size: 0.85rem;
			font-weight: 600;
			text-transform: uppercase;
			letter-spacing: 0.07em;
			color: rgba(255, 255, 255, 0.78);
		}
	}

	.stat-list {
		list-style: none;
		padding: 0;
		margin: 0;
		display: flex;
		flex-direction: column;
		gap: 9px;
		text-align: left;

		&.dense {
			gap: 6px;

			.stat-item {
				padding: 8px 14px;
				border-radius: 10px;

				.item-label {
					font-size: 0.85rem;
				}
				.item-value {
					font-size: 0.9rem;
				}
			}
		}

		.stat-item {
			display: flex;
			justify-content: space-between;
			align-items: center;
			gap: 12px;
			padding: 12px 16px;
			background: rgba(0, 0, 0, 0.3);
			border-radius: 13px;
			border: 1px solid rgba(255, 255, 255, 0.08);
			animation: popIn 0.35s ease backwards;
			animation-delay: var(--delay);

			.item-label {
				font-weight: 600;
				font-size: 0.92rem;
				overflow: hidden;
				text-overflow: ellipsis;
				white-space: nowrap;
			}

			.item-value {
				font-weight: 800;
				font-size: 0.98rem;
				color: #fde047;
				white-space: nowrap;
			}
		}
	}

	.chip-grid {
		display: flex;
		flex-wrap: wrap;
		justify-content: center;
		gap: 7px;

		.stat-chip {
			display: inline-flex;
			align-items: center;
			gap: 6px;
			padding: 6px 11px;
			background: rgba(255, 255, 255, 0.1);
			border: 1px solid rgba(255, 255, 255, 0.14);
			border-radius: 999px;
			font-size: 0.8rem;
			animation: popIn 0.35s ease backwards;
			animation-delay: var(--delay);

			.chip-label {
				text-transform: capitalize;
				color: rgba(255, 255, 255, 0.82);
				font-weight: 600;
			}

			.chip-value {
				color: #fde047;
				font-weight: 800;
			}
		}
	}

	.mini-chart {
		position: relative;
		z-index: 15;
		display: flex;
		align-items: flex-end;
		justify-content: space-between;
		gap: 6px;
		height: 124px;
		padding: 16px 12px 10px;
		background: rgba(0, 0, 0, 0.28);
		border-radius: 16px;
		border: 1px solid rgba(255, 255, 255, 0.1);

		&.compact {
			gap: 3px;
			padding: 16px 10px 10px;

			.bar-fill {
				max-width: 10px;
				border-radius: 3px 3px 1px 1px;
			}

			.bar-label {
				font-size: 0.65rem;
			}
		}

		.bar-col {
			position: relative;
			flex: 1;
			height: 100%;
			display: flex;
			flex-direction: column;
			align-items: center;
			gap: 6px;
			background: transparent;
			border: none;
			padding: 0;
			color: inherit;
			cursor: pointer;

			&:first-child .bar-tooltip,
			&:nth-child(2) .bar-tooltip {
				left: 0;
				transform: none;
			}

			&:last-child .bar-tooltip,
			&:nth-last-child(2) .bar-tooltip {
				left: auto;
				right: 0;
				transform: none;
			}

			&:hover,
			&.active {
				.bar-fill {
					filter: brightness(1.2);
					transform: scaleX(1.15);
				}

				.bar-label {
					opacity: 1;
					color: #fde047;
				}
			}

			.bar-tooltip {
				position: absolute;
				bottom: calc(100% + 6px);
				left: 50%;
				transform: translateX(-50%);
				background: rgba(15, 23, 42, 0.95);
				border: 1px solid rgba(253, 224, 71, 0.45);
				color: #ffffff;
				padding: 4px 8px;
				border-radius: 8px;
				font-size: 0.74rem;
				font-weight: 700;
				white-space: nowrap;
				pointer-events: none;
				box-shadow: 0 6px 16px rgba(0, 0, 0, 0.45);
				display: flex;
				align-items: center;
				gap: 5px;
				z-index: 30;

				.tooltip-month {
					color: rgba(255, 255, 255, 0.72);
				}

				.tooltip-val {
					color: #fde047;
				}
			}

			.bar-track {
				flex: 1;
				width: 100%;
				display: flex;
				align-items: flex-end;
				justify-content: center;
			}

			.bar-fill {
				width: 100%;
				max-width: 18px;
				background: linear-gradient(to top, rgba(253, 224, 71, 0.65), #fde047);
				border-radius: 5px 5px 2px 2px;
				transition:
					height 0.4s ease,
					transform 0.15s ease,
					filter 0.15s ease;
			}

			.bar-label {
				min-height: 0.9rem;
				font-size: 0.72rem;
				font-weight: 700;
				opacity: 0.75;
				transition:
					opacity 0.15s ease,
					color 0.15s ease;
			}
		}
	}

	@keyframes popIn {
		from {
			opacity: 0;
			transform: translateY(10px) scale(0.97);
		}
		to {
			opacity: 1;
			transform: translateY(0) scale(1);
		}
	}
</style>
