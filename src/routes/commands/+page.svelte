<script lang="ts">
	import { GetCommands } from '$lib/API/Bot';
	import { page } from '$app/state';
	import { onMount } from 'svelte';
	import { can } from '$lib/stores/permissions';
	import Button from '$components/Button.svelte';
	import {
		DankFixEmote,
		StvLogo,
		BroadcasterIcon,
		ModeratorIcon,
		PepegaReadingEmote,
		TurtegEmote
	} from '$lib/assets';
	import { Empty, MagnifyingGlass, Warning, X } from 'phosphor-svelte';

	interface CommandCategory {
		name: string;
		description: string;
		commands: Command[];
	}

	let search = $state('');
	let selectedCategory = $state('All Commands');
	let commandCategories: CommandCategory[] = $state([]);
	let isLoading = $state(true);
	let error = $state('');
	let searchEl: HTMLInputElement | undefined = $state();

	const categoryMeta: Record<
		string,
		{ description: string; icon: { type: 'emoji' | 'img'; value: string } }
	> = {
		'All Commands': {
			description: 'All available TurtegBot commands, grouped by category',
			icon: { type: 'emoji', value: '♾️' }
		},
		Staff: {
			description: 'Bot staff and admin commands',
			icon: { type: 'img', value: DankFixEmote }
		},
		Broadcaster: {
			description: 'Broadcaster-level management commands',
			icon: { type: 'img', value: BroadcasterIcon }
		},
		Moderation: {
			description: 'Channel moderation and configuration',
			icon: { type: 'img', value: ModeratorIcon }
		},
		'XMAS Event': {
			description: 'Seasonal XMAS event commands. You can receive a free cosmetic for gifting someone 10 times!',
			icon: { type: 'emoji', value: '❄️' }
		},
		Turtles: {
			description: 'Turtle economy commands',
			icon: { type: 'img', value: TurtegEmote }
		},
		'7TV': {
			description: '7TV emote management commands',
			icon: { type: 'img', value: StvLogo }
		},
		Support: {
			description: 'Support and help commands',
			icon: { type: 'emoji', value: '❓' }
		},
		Spotify: {
			description: 'Spotify integration commands',
			icon: { type: 'img', value: 'https://cdn.brandfetch.io/spotify.com/symbol' }
		},
		'Media Requests': {
			description: 'Media request commands',
			icon: { type: 'emoji', value: '🎵' }
		},
		Miscellaneous: {
			description: 'General purpose commands',
			icon: { type: 'img', value: PepegaReadingEmote }
		}
	};

	async function loadCommands() {
		error = '';
		isLoading = true;
		try {
			const commands = await GetCommands();
			if (commands) commandCategories = transformCommands(commands);
			else error = 'No commands found';
		} catch (e: any) {
			error = e?.message ?? 'Failed to load commands';
		} finally {
			isLoading = false;
		}
	}

	function transformCommands(raw: Command[]): CommandCategory[] {
		const categories: CommandCategory[] = [];

		for (const cmd of raw) {
			if (cmd.category === 'Special') continue;
			if (cmd.required_channel_power == null && cmd.required_permission != null) {
				const hasAccess =
					$can('command.global.bypass') ||
					$can(`command.category.${cmd.category}`) ||
					$can(`command.${cmd.name}.bypass`) ||
					$can(cmd.required_permission);
				if (!hasAccess) continue;
			}
			const catName = cmd.category || 'Miscellaneous';
			let category = categories.find((c) => c.name === catName);
			if (!category) {
				category = {
					name: catName,
					description: categoryMeta[catName]?.description ?? '',
					commands: []
				};
				categories.push(category);
			}
			category.commands.push(cmd);
		}

		return categories;
	}

	function getIcon(name: string) {
		return categoryMeta[name]?.icon ?? { type: 'img' as const, value: PepegaReadingEmote };
	}

	function matches(cmd: Command, query: string) {
		const q = query.trim().toLowerCase().replace(/^#/, '');
		if (!q) return true;
		return (
			cmd.name.toLowerCase().includes(q) ||
			cmd.description.some((d) => d.toLowerCase().includes(q))
		);
	}

	function select(name: string) {
		selectedCategory = name;
		search = '';
		history.replaceState(
			history.state,
			'',
			name === 'All Commands' ? page.url.pathname : `#${name}`
		);
	}

	function onKey(e: KeyboardEvent) {
		const t = e.target as HTMLElement | null;
		const typing = t && (t.tagName === 'INPUT' || t.tagName === 'TEXTAREA' || t.isContentEditable);
		if (e.key === '/' && !typing && !e.ctrlKey && !e.metaKey && !e.altKey) {
			e.preventDefault();
			searchEl?.focus();
		}
	}

	let isAll = $derived(selectedCategory === 'All Commands');
	let activeCategory = $derived(commandCategories.find((c) => c.name === selectedCategory));
	let totalCount = $derived(commandCategories.reduce((sum, cat) => sum + cat.commands.length, 0));
	let showGrouped = $derived(isAll && !search.trim());

	let visibleCommands = $derived(
		(isAll ? commandCategories.flatMap((c) => c.commands) : (activeCategory?.commands ?? [])).filter(
			(cmd) => matches(cmd, search)
		)
	);
	let headerCount = $derived(showGrouped ? totalCount : visibleCommands.length);

	onMount(async () => {
		await loadCommands();

		const hash = decodeURIComponent(page.url.hash.substring(1)).toLowerCase();
		if (hash) {
			const key = Object.keys(categoryMeta).find(
				(x) => x.toLowerCase().replace(/\s+/g, '') === hash.replace(/\s+/g, '')
			);
			if (key) selectedCategory = key;
		}
	});
</script>

<svelte:head>
	<title>Commands | TurtegBot</title>
</svelte:head>

<svelte:window onkeydown={onKey} />

{#snippet glyph(name: string)}
	{@const i = getIcon(name)}
	{#if i.type === 'emoji'}
		<span class="emoji">{i.value}</span>
	{:else}
		<img src={i.value} alt="" />
	{/if}
{/snippet}

{#snippet chip(command: Command)}
	<a class="entry" href="/commands/{command.name}">
		<span class="entry-name"><span class="hash">#</span>{command.name}</span>
		{#if command.description.length > 0}
			<p class="entry-desc">{command.description[0]}</p>
		{/if}
		{#if command.usage}
			<code class="entry-usage">{command.usage}</code>
		{/if}
	</a>
{/snippet}

<div class="page">
	<header class="top">
		<h1>Commands</h1>
		<label class="search">
			<MagnifyingGlass size={16} weight="bold" fill="white" />
			<input
				bind:this={searchEl}
				type="text"
				placeholder="Search commands..."
				bind:value={search}
				autocomplete="off"
				spellcheck="false"
				disabled={isLoading}
			/>
			{#if search}
				<button type="button" class="clear" onclick={() => (search = '')} aria-label="Clear search">
					<X weight="bold" size={14} />
				</button>
			{:else}
				<kbd>/</kbd>
			{/if}
		</label>
	</header>

	<div class="layout">
		<nav class="sidebar" aria-label="Command categories">
			<button
				type="button"
				class="cat-btn"
				class:active={isAll}
				aria-current={isAll ? 'true' : undefined}
				onclick={() => select('All Commands')}
			>
				<span class="cat-icon">{@render glyph('All Commands')}</span>
				<span class="cat-label">All Commands</span>
				<span class="cat-count">{totalCount}</span>
			</button>

			{#each commandCategories as category (category.name)}
				{@const active = selectedCategory === category.name}
				<button
					type="button"
					class="cat-btn"
					class:active
					aria-current={active ? 'true' : undefined}
					onclick={() => select(category.name)}
				>
					<span class="cat-icon">{@render glyph(category.name)}</span>
					<span class="cat-label">{category.name}</span>
					<span class="cat-count">{category.commands.length}</span>
				</button>
			{/each}
		</nav>

		<main>
			{#if isLoading}
				<div class="state">
					<span class="spinner"></span>
					<p>Loading commands…</p>
				</div>
			{:else if error}
				<div class="state">
					<Warning size={32} />
					<p>Could not load commands: <strong>{error}</strong></p>
					<Button variant="normal" onclick={loadCommands}>Retry</Button>
				</div>
			{:else}
				<div class="summary">
					<p>{categoryMeta[selectedCategory]?.description ?? activeCategory?.description ?? ''}</p>
					<span>{headerCount} command{headerCount === 1 ? '' : 's'}</span>
				</div>

				{#if showGrouped}
					{#each commandCategories as category (category.name)}
						<section class="group">
							<div class="group-title">
								<h2>
									<span class="group-icon">{@render glyph(category.name)}</span>
									{category.name}
								</h2>
								<hr />
							</div>
							<div class="entries">
								{#each category.commands as command (command.name)}
									{@render chip(command)}
								{/each}
							</div>
						</section>
					{/each}
				{:else if visibleCommands.length === 0}
					<div class="state">
						<Empty size={32} />
						<p>No commands match "<strong>{search}</strong>"</p>
					</div>
				{:else}
					<div class="entries">
						{#each visibleCommands as command (command.name)}
							{@render chip(command)}
						{/each}
					</div>
				{/if}
			{/if}
		</main>
	</div>
</div>

<style lang="scss">
	.page {
		flex: 1;
		width: 100%;
		max-width: 1100px;
		margin: 0 auto;
		padding: 32px 24px 80px;
		box-sizing: border-box;
		font-family: 'Inter', Arial, sans-serif;
	}

	.top {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 24px;
		margin-bottom: 20px;

		h1 {
			margin: 0;
			font-size: 1.8rem;
		}
	}

	.search {
		display: flex;
		align-items: center;
		gap: 8px;
		width: 100%;
		max-width: 300px;
		box-sizing: border-box;
		padding: 5px 10px;
		background: #0c0c0c;
		border-radius: 4px;
		outline: 1px solid transparent;
		transition: outline-color 0.15s ease;

		input {
			flex: 1;
			min-width: 0;
			padding: 4px 0;
			background: transparent;
			border: none;
			color: white;
			font-size: 0.9rem;

			&:hover,
			&:focus {
				background: transparent;
				outline: none;
			}
			&::placeholder {
				color: #888;
			}
			&:disabled {
				opacity: 0.4;
				cursor: not-allowed;
			}
		}
		kbd {
			font-family: monospace;
			font-size: 0.75rem;
			color: #777;
			padding: 1px 6px;
			border: 1px solid #333;
			border-radius: 4px;
		}
	}
	.clear {
		display: flex;
		padding: 4px;
		background: none;
		border: none;
		color: #777;
		cursor: pointer;

		&:hover {
			color: white;
		}
	}

	.layout {
		display: flex;
		align-items: flex-start;
		gap: 28px;
	}

	.sidebar {
		display: flex;
		flex-direction: column;
		gap: 2px;
		width: 210px;
		flex-shrink: 0;
		position: sticky;
		top: 69px;
		padding: 8px;
		box-sizing: border-box;
		background-color: #101010;
		border-radius: 10px;
	}

	.cat-btn {
		display: flex;
		align-items: center;
		gap: 8px;
		width: 100%;
		padding: 8px 10px;
		background: transparent;
		border: none;
		border-radius: 6px;
		color: #aaa;
		font: inherit;
		font-size: 0.85rem;
		text-align: left;
		cursor: pointer;
		transition:
			background-color 0.12s ease,
			color 0.12s ease;

		&:hover {
			background-color: #151515;
			color: white;
		}
		&:focus-visible {
			outline: 1px solid #555;
		}
	
		&.active {
			background-color: #151515;
			color: #40ff00;
			font-weight: 500;

			.cat-count {
				color: #40ff00;
			}
		}
	}

	.cat-icon {
		display: flex;
		align-items: center;
		justify-content: center;
		width: 20px;
		height: 20px;
		flex-shrink: 0;
	}

	.cat-label {
		flex: 1;
		min-width: 0;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}

	.cat-count {
		flex-shrink: 0;
		font-size: 0.75rem;
		color: gray;
	}

	.emoji {
		font-size: 15px;
		line-height: 1;
	}
	img {
		width: 20px;
		height: 20px;
		object-fit: contain;
		border-radius: 3px;
	}

	@property --border-angle {
		syntax: '<angle>';
		inherits: false;
		initial-value: 0deg;
	}

	.cat-btn.xmas-event {
		border: 1px solid transparent;

		background:
			linear-gradient(#121212, #132225) padding-box,
			conic-gradient(
					from var(--border-angle),
					rgba(0, 162, 255, 0.9),
					rgb(238, 255, 0),
					rgba(0, 162, 255, 0.2),
					rgba(0, 162, 255, 0.9)
				)
				border-box;

		animation: spin-xmas-border 3s linear infinite;

		.cat-label {
			color: rgb(0, 208, 255);
			font-weight: 500;
		}

		.cat-count {
			color: rgb(0, 208, 255);
		}
	}

	@keyframes spin-xmas-border {
		to {
			--border-angle: 360deg;
		}
	}

	main {
		flex: 1;
		min-width: 0;
	}
	.summary {
		display: flex;
		justify-content: space-between;
		gap: 16px;
		margin-bottom: 16px;
		font-size: 0.85rem;
		color: gray;

		p {
			margin: 0;
		}
		span {
			white-space: nowrap;
		}
	}

	.group {
		margin-bottom: 28px;
	}
	.group-title {
		h2 {
			display: flex;
			align-items: center;
			gap: 10px;
			margin: 0;
			font-size: 1.2rem;
		}
		.group-icon {
			display: flex;
			align-items: center;
			justify-content: center;
			width: 24px;
			height: 24px;
			flex-shrink: 0;

			.emoji {
				font-size: 18px;
			}
			img {
				width: 24px;
				height: 24px;
			}
		}
		hr {
			width: 100%;
			height: 1px;
			border: 0;
			background-color: #303030;
			margin: 8px 0 12px;
		}
	}

	.entries {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
		gap: 10px;
	}
	.entry {
		display: flex;
		flex-direction: column;
		gap: 6px;
		min-width: 0;
		padding: 12px 14px;
		background-color: #101010;
		border: 1px solid transparent;
		border-radius: 8px;
		color: white;
		text-decoration: none;
		transition:
			border-color 0.12s ease,
			background-color 0.12s ease;

		&:hover {
			background-color: #151515;
		}
		&:focus-visible {
			background-color: #151515;
			outline: 1px solid #555;
		}
	}
	.entry-name {
		font-family: monospace;
		font-size: 0.95rem;
		font-weight: 600;
		transition: color 0.12s ease;
	}
	.hash {
		color: #40ff00;
		opacity: 0.5;
	}
	.entry-desc {
		margin: 0;
		font-size: 0.85rem;
		line-height: 1.5;
		color: #aaa;
	}
	.entry-usage {
		display: block;
		margin-top: auto;
		padding: 5px 8px;
		font-size: 0.8rem;
		color: #40ff00;
		background-color: #0c0c0c;
		border-radius: 4px;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}

	.state {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 12px;
		padding: 80px 20px;
		color: gray;
		text-align: center;

		p {
			margin: 0;
		}
		strong {
			color: white;
		}
	}
	.spinner {
		width: 28px;
		height: 28px;
		border: 2px solid #222;
		border-top-color: #40ff00;
		border-radius: 50%;
		animation: spin 0.7s linear infinite;
	}
	@keyframes spin {
		to {
			transform: rotate(360deg);
		}
	}
	@media (prefers-reduced-motion: reduce) {
		.spinner {
			animation-duration: 2s;
		}
	}

	@media (max-width: 640px) {
		.page {
			padding: 20px 16px 40px;
		}
		.top {
			flex-direction: column;
			align-items: stretch;
		}
		.search {
			max-width: none;
		}
		.layout {
			flex-direction: column;
			align-items: stretch;
			gap: 20px;
		}
		.sidebar {
			width: 100%;
			position: static;
			flex-direction: row;
			gap: 4px;
			overflow-x: auto;
			scrollbar-width: thin;
		}
		.cat-btn {
			width: auto;
			flex-shrink: 0;
			white-space: nowrap;
			padding: 6px 10px;
		}
		.cat-count {
			display: none;
		}
		.entries {
			grid-template-columns: 1fr;
		}
	}
</style>
