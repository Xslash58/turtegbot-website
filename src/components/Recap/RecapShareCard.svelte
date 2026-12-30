<script lang="ts">
	import type { Recap } from '$lib/API/Models/Recap';
	import type { User } from '$lib/API/Models/Users';

	let {
		user,
		userRecap,
		year
	}: {
		user: User;
		userRecap: Recap;
		year: string;
	} = $props();

	let cardEl: HTMLElement | undefined = $state();
	let status = $state<'idle' | 'copying' | 'copied' | 'saved'>('idle');

	let netTurtles = $derived(userRecap.turtles_collected - userRecap.turtles_lost);
	let topCommands = $derived((userRecap.top_commands ?? []).slice(0, 3));
	let topChannels = $derived((userRecap.top_channels ?? []).slice(0, 3));

	let emoteBreakdown = $derived.by(() => {
		const raw = userRecap.emote_actions as unknown;
		if (Array.isArray(raw)) {
			return raw as { action: string; count: number }[];
		}
		if (raw && typeof raw === 'object') {
			return Object.entries(raw as Record<string, number>)
				.map(([action, count]) => ({ action, count: Number(count) || 0 }))
				.sort((a, b) => b.count - a.count);
		}
		return [];
	});

	async function renderPngBlob(): Promise<Blob | null> {
		if (!cardEl) return null;
		return null;
	}

	async function copyCardImage() {
		status = 'copying';
		try {
			const blob = await renderPngBlob();
			if (!blob) return;
			await navigator.clipboard.write([new ClipboardItem({ 'image/png': blob })]);
			status = 'copied';
			setTimeout(() => (status = 'idle'), 2000);
		} catch {
			await downloadCardImage();
		}
	}

	async function downloadCardImage() {
		const blob = await renderPngBlob();
		if (!blob) return;
		const url = URL.createObjectURL(blob);
		const a = document.createElement('a');
		a.href = url;
		a.download = `turteg-recap-${user.display_name}-${year}.png`;
		a.click();
		URL.revokeObjectURL(url);
		status = 'saved';
		setTimeout(() => (status = 'idle'), 2000);
	}

	async function copyTwitchChatLine() {
		const topCmd = topCommands[0];
		const parts = [
			`🐢 ${user.display_name}'s ${year} TurtegBot Recap:`,
			`${userRecap.total_commands.toLocaleString()} cmds (${userRecap.active_days}d active, ${userRecap.longest_streak_days}d streak)`,
			topCmd ? `Top: ${topCmd.name} (${topCmd.count}x)` : null,
			`Turtles: ${netTurtles >= 0 ? '+' : ''}${netTurtles} net (${userRecap.turtles_collected} won / ${userRecap.turtles_lost} lost / ${userRecap.turtles_robbed} robbed)`,
			userRecap.total_7tv_actions > 0 ? `7TV: ${userRecap.total_7tv_actions} actions` : null,
			`Reminders: ${userRecap.sent_reminders} sent / ${userRecap.received_reminders} recv`,
			`🔗 turteg.xslash.ovh/recap/${year}`
		].filter(Boolean);

		await navigator.clipboard.writeText(parts.join(' • '));
		status = 'copied';
		setTimeout(() => (status = 'idle'), 2000);
	}
</script>

<div class="share-wrapper">
	<article class="share-card" bind:this={cardEl}>
		<header class="card-top">
			<div class="top-row">
				<span class="pill">TURTEGBOT {year}</span>
				<span class="channels-badge">{userRecap.used_channels} channels</span>
			</div>
			<h2>{user.display_name}</h2>
			<p class="sub">
				Top channel: <strong>#{userRecap.top_channel}</strong>
				({userRecap.top_channel_commands.toLocaleString()}
				commands)
			</p>
		</header>

		<!-- Top 4 Core Activity Metrics -->
		<div class="kpi-row">
			<div class="kpi">
				<span class="val">{userRecap.total_commands.toLocaleString()}</span>
				<span class="lbl">Commands</span>
			</div>
			<div class="kpi">
				<span class="val">{userRecap.unique_commands.toLocaleString()}</span>
				<span class="lbl">Unique</span>
			</div>
			<div class="kpi">
				<span class="val">{userRecap.active_days}</span>
				<span class="lbl">Active Days</span>
			</div>
			<div class="kpi">
				<span class="val">{userRecap.longest_streak_days}</span>
				<span class="lbl">Best Streak</span>
			</div>
		</div>

		<!-- Top Commands & Top Channels Side-by-Side -->
		<div class="two-col">
			<div class="panel">
				<span class="panel-title">Top Commands</span>
				{#each topCommands as cmd, i}
					<div class="mini-row">
						<span>#{i + 1} {cmd.name}</span>
						<strong>{cmd.count}x</strong>
					</div>
				{/each}
			</div>

			<div class="panel">
				<span class="panel-title">Top Channels</span>
				{#each topChannels as ch, i}
					<div class="mini-row">
						<span>#{i + 1} {ch.name}</span>
						<strong>{ch.count.toLocaleString()}</strong>
					</div>
				{/each}
			</div>
		</div>

		<!-- Schedule, Turtles, 7TV & Reminders Bento -->
		<div class="bento-grid">
			<div class="panel">
				<span class="panel-title">Schedule</span>
				<div class="mini-row">
					<span>Peak Hour</span>
					<strong>{String(userRecap.peak_hour).padStart(2, '0')}:00</strong>
				</div>
				<div class="mini-row">
					<span>Top Day</span>
					<strong>{userRecap.top_weekday}</strong>
				</div>
				<div class="mini-row">
					<span>Best Day</span>
					<strong>{userRecap.busiest_day?.commands ?? 0} cmds</strong>
				</div>
			</div>

			<div class="panel">
				<span class="panel-title">
					Turtles ({netTurtles >= 0 ? '+' : ''}{netTurtles})
				</span>
				<div class="mini-row">
					<span>Won / Lost</span>
					<strong>{userRecap.turtles_collected} / {userRecap.turtles_lost}</strong>
				</div>
				<div class="mini-row">
					<span>Robbed</span>
					<strong>{userRecap.turtles_robbed}</strong>
				</div>
				<div class="mini-row">
					<span>Duels</span>
					<strong>{userRecap.duels}</strong>
				</div>
			</div>

			<div class="panel">
				<span class="panel-title">7TV ({userRecap.total_7tv_actions})</span>
				<div class="mini-row">
					<span>Presence / Cosm.</span>
					<strong>{userRecap.presence_updates} / {userRecap.cosmetic_changes}</strong>
				</div>
				<div class="mini-row">
					<span>Top Tag / Anim.</span>
					<strong
						>{userRecap.top_emote_tag ? `#${userRecap.top_emote_tag}` : '—'} • {Math.round(
							userRecap.animated_emote_pct ?? 0
						)}%</strong
					>
				</div>
				{#if emoteBreakdown.length > 0}
					<div class="chip-line">
						{#each emoteBreakdown as item}
							<span>{item.action} {item.count}</span>
						{/each}
					</div>
				{/if}
			</div>

			<div class="panel">
				<span class="panel-title">Reminders</span>
				<div class="mini-row">
					<span>Sent / Recv</span>
					<strong>{userRecap.sent_reminders} / {userRecap.received_reminders}</strong>
				</div>
				{#if userRecap.top_reminder_target}
					<div class="mini-row">
						<span>Top Target</span>
						<strong
							>{userRecap.top_reminder_target.username} ({userRecap.top_reminder_target
								.count}x)</strong
						>
					</div>
				{/if}
				{#if userRecap.top_reminder_sender}
					<div class="mini-row">
						<span>Top Sender</span>
						<strong
							>{userRecap.top_reminder_sender.username} ({userRecap.top_reminder_sender
								.count}x)</strong
						>
					</div>
				{/if}
			</div>
		</div>

		<footer class="card-foot">
			<span>turteg.xslash.ovh/recap/{year}</span>
			<span>ID {userRecap.user_id}</span>
		</footer>
	</article>

	<div class="share-actions">
		<button type="button" onclick={copyCardImage}>
			{status === 'copied' ? 'Copied!' : 'Copy Card PNG'}
		</button>
		<button type="button" onclick={downloadCardImage}>
			{status === 'saved' ? 'Saved!' : 'Download PNG'}
		</button>
		<button type="button" onclick={copyTwitchChatLine}>Copy Twitch Flex</button>
	</div>
</div>

<style lang="scss">
	.share-wrapper {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 14px;
	}

	.share-card {
		width: 460px;
		padding: 20px;
		border-radius: 20px;
		background: linear-gradient(155deg, #2e1065 0%, #1e1b4b 46%, #080c14 100%);
		border: 1px solid rgba(255, 255, 255, 0.14);
		color: #fff;
		display: flex;
		flex-direction: column;
		gap: 12px;
		text-align: left;
		box-shadow: 0 20px 40px rgba(0, 0, 0, 0.55);

		@media (max-width: 500px) {
			width: 100%;
			padding: 16px;
		}
	}

	.card-top {
		.top-row {
			display: flex;
			justify-content: space-between;
			align-items: center;
			margin-bottom: 6px;
		}

		.pill {
			font-size: 0.68rem;
			font-weight: 800;
			letter-spacing: 0.08em;
			color: #fde047;
			background: rgba(253, 224, 71, 0.14);
			padding: 3px 9px;
			border-radius: 999px;
		}

		.channels-badge {
			font-size: 0.72rem;
			color: rgba(255, 255, 255, 0.65);
		}

		h2 {
			margin: 0;
			font-size: 1.5rem;
			line-height: 1.15;
		}

		.sub {
			margin: 3px 0 0;
			font-size: 0.8rem;
			color: rgba(255, 255, 255, 0.72);

			strong {
				color: #fde047;
			}
		}
	}

	.kpi-row {
		display: grid;
		grid-template-columns: repeat(4, 1fr);
		gap: 8px;

		.kpi {
			padding: 10px 6px;
			border-radius: 12px;
			background: rgba(255, 255, 255, 0.08);
			text-align: center;

			.val {
				display: block;
				font-size: 1.15rem;
				font-weight: 900;
				color: #fde047;
				line-height: 1.1;
			}

			.lbl {
				display: block;
				margin-top: 3px;
				font-size: 0.65rem;
				text-transform: uppercase;
				letter-spacing: 0.04em;
				color: rgba(255, 255, 255, 0.7);
			}
		}
	}

	.two-col,
	.bento-grid {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 8px;
	}

	.panel {
		padding: 10px 11px;
		border-radius: 12px;
		background: rgba(255, 255, 255, 0.06);
		border: 1px solid rgba(255, 255, 255, 0.07);
		display: flex;
		flex-direction: column;
		gap: 5px;

		.panel-title {
			font-size: 0.68rem;
			font-weight: 800;
			text-transform: uppercase;
			letter-spacing: 0.06em;
			color: #c4b5fd;
			margin-bottom: 1px;
		}

		.mini-row {
			display: flex;
			justify-content: space-between;
			align-items: center;
			gap: 6px;
			font-size: 0.74rem;

			span {
				color: rgba(255, 255, 255, 0.78);
				overflow: hidden;
				text-overflow: ellipsis;
				white-space: nowrap;
			}

			strong {
				color: #fff;
				font-weight: 700;
				white-space: nowrap;
			}
		}

		.chip-line {
			display: flex;
			flex-wrap: wrap;
			gap: 4px;
			margin-top: 2px;

			span {
				font-size: 0.64rem;
				padding: 2px 6px;
				border-radius: 999px;
				background: rgba(255, 255, 255, 0.1);
				color: #fde047;
				text-transform: capitalize;
				font-weight: 600;
			}
		}
	}

	.card-foot {
		display: flex;
		justify-content: space-between;
		font-size: 0.7rem;
		color: rgba(255, 255, 255, 0.48);
		border-top: 1px solid rgba(255, 255, 255, 0.1);
		padding-top: 8px;
	}

	.share-actions {
		display: flex;
		flex-wrap: wrap;
		justify-content: center;
		gap: 8px;

		button {
			padding: 8px 14px;
			border-radius: 999px;
			border: 1px solid rgba(255, 255, 255, 0.18);
			background: rgba(255, 255, 255, 0.1);
			color: #fff;
			font-weight: 600;
			font-size: 0.82rem;
			cursor: pointer;

			&:hover {
				background: rgba(255, 255, 255, 0.2);
			}
		}
	}
</style>
