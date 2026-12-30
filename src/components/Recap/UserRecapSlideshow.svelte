<script lang="ts">
	import type { Recap } from '$lib/API/Models/Recap';
	import type { User } from '$lib/API/Models/Users';
	import RecapStoryShell, { type ChartBar, type StorySlide } from './RecapStoryShell.svelte';

	let {
		user,
		userRecap,
		year,
		activeTheme = $bindable('purple'),
		onClose
	}: {
		user: User;
		userRecap: Recap;
		year: string;
		activeTheme?: StorySlide['theme'];
		onClose?: () => void;
	} = $props();

	const MONTH_NAMES = [
		'Jan',
		'Feb',
		'Mar',
		'Apr',
		'May',
		'Jun',
		'Jul',
		'Aug',
		'Sep',
		'Oct',
		'Nov',
		'Dec'
	];

	function formatHour(hour: number): string {
		const normalized = ((hour % 24) + 24) % 24;
		return `${String(normalized).padStart(2, '0')}:00`;
	}

	function formatDuration(totalSeconds: number | null | undefined): string {
		const secs = Math.max(0, Math.floor(Number(totalSeconds) || 0));
		const days = Math.floor(secs / 86400);
		const hours = Math.floor((secs % 86400) / 3600);
		const minutes = Math.floor((secs % 3600) / 60);
		const remSecs = secs % 60;

		if (days > 0) return hours > 0 ? `${days}d ${hours}h ${minutes}m` : `${days}d ${minutes}m`;
		if (hours > 0) return minutes > 0 ? `${hours}h ${minutes}m` : `${hours}h`;
		if (minutes > 0) return `${minutes}m ${remSecs}s`;
		return `${remSecs}s`;
	}

	function buildMonthlyChart(usage: Record<string, number>) {
		const entries = Object.entries(usage ?? {}).sort(([a], [b]) => Number(a) - Number(b));
		if (entries.length === 0) return undefined;
		const max = Math.max(...entries.map(([, count]) => count), 1);
		const bars: ChartBar[] = entries.map(([key, count]) => {
			const monthName = MONTH_NAMES[Number(key) - 1] ?? key;
			return {
				axisLabel: monthName[0],
				tooltipLabel: monthName,
				count,
				pct: Math.round((count / max) * 100)
			};
		});
		return { ariaLabel: 'Monthly command usage', bars };
	}

	function buildHourlyChart(usage: Record<string, number>) {
		const entries = Object.entries(usage ?? {});
		if (entries.length === 0) return undefined;

		// Ensure all 24 hours (0..23) are represented in chronological order
		const hours = Array.from({ length: 24 }, (_, h) => ({
			hour: h,
			count: usage[String(h)] ?? usage[String(h).padStart(2, '0')] ?? 0
		}));

		const max = Math.max(...hours.map((h) => h.count), 1);
		const bars: ChartBar[] = hours.map(({ hour, count }) => ({
			axisLabel: hour % 6 === 0 ? String(hour).padStart(2, '0') : '',
			tooltipLabel: formatHour(hour),
			count,
			pct: Math.round((count / max) * 100)
		}));

		return {
			ariaLabel: 'Hourly command usage',
			compact: true,
			bars
		};
	}

	interface UserTitleResult {
		title: string;
		subtitle: string;
		theme: StorySlide['theme'];
		chips: { label: string; value: string | number }[];
	}

	function computeUserTitle(recap: Recap): UserTitleResult {
		const netTurtles = recap.turtles_collected - recap.turtles_lost;
		const topCommand = recap.top_commands?.[0];
		const topCommandShare =
			topCommand && recap.total_commands > 0 ? topCommand.count / recap.total_commands : 0;
		const topChannelShare =
			recap.top_channel && recap.total_commands > 0
				? recap.top_channel_commands / recap.total_commands
				: 0;
		const normalizedPeakHour = ((recap.peak_hour % 24) + 24) % 24;

		type Candidate = {
			score: number;
			title: string;
			subtitle: string;
			theme: StorySlide['theme'];
		};

		const candidates: Candidate[] = [];

		if (recap.total_commands >= 2000) {
			candidates.push({
				score: recap.total_commands / 2000,
				title: 'Command Overlord',
				subtitle: `With ${recap.total_commands.toLocaleString()} commands executed, you practically run the bot.`,
				theme: 'crimson'
			});
		}

		if (recap.total_7tv_actions >= 400) {
			candidates.push({
				score: recap.total_7tv_actions / 400,
				title: '7TV Grandmaster',
				subtitle: `Shaping chat culture one emote at a time with ${recap.total_7tv_actions.toLocaleString()} 7TV actions.`,
				theme: 'cyber'
			});
		}

		if (recap.turtles_robbed >= 100) {
			candidates.push({
				score: recap.turtles_robbed / 125,
				title: 'Shell Outlaw',
				subtitle: `No turtle stash was safe - you made off with ${recap.turtles_robbed.toLocaleString()} robbed turtles.`,
				theme: 'crimson'
			});
		}

		if (netTurtles >= 500) {
			candidates.push({
				score: netTurtles / 800,
				title: 'Shell Magnate',
				subtitle: `Built an empire of +${netTurtles.toLocaleString()} net turtles through sheer hustle.`,
				theme: 'emerald'
			});
		}

		if (netTurtles <= -200) {
			candidates.push({
				score: Math.abs(netTurtles) / 350,
				title: 'Turtle Philanthropist',
				subtitle: `Kept the economy flowing by donating ${Math.abs(netTurtles).toLocaleString()} net turtles back.`,
				theme: 'amber'
			});
		}

		if (recap.duels >= 15) {
			candidates.push({
				score: recap.duels / 15,
				title: 'Arena Gladiator',
				subtitle: `Never backed down from a fight with ${recap.duels.toLocaleString()} duels under your belt.`,
				theme: 'crimson'
			});
		}

		if (recap.longest_streak_days >= 10) {
			candidates.push({
				score: recap.longest_streak_days / 5,
				title: 'Iron Streaker',
				subtitle: `Showed up for ${recap.longest_streak_days} days straight without missing a beat.`,
				theme: 'amber'
			});
		}

		if (recap.sent_reminders >= 25 && recap.sent_reminders >= recap.received_reminders) {
			candidates.push({
				score: recap.sent_reminders / 25,
				title: 'Town Crier',
				subtitle: `Kept everyone on schedule with ${recap.sent_reminders.toLocaleString()} reminders sent.`,
				theme: 'indigo'
			});
		}

		if (recap.received_reminders >= 25 && recap.received_reminders > recap.sent_reminders) {
			candidates.push({
				score: recap.received_reminders / 25,
				title: 'Most Wanted',
				subtitle: `Chat couldn't stop pinging you - ${recap.received_reminders.toLocaleString()} reminders received.`,
				theme: 'indigo'
			});
		}

		if (recap.used_channels >= 12) {
			candidates.push({
				score: recap.used_channels / 12,
				title: 'Chat Nomad',
				subtitle: `Left your mark across ${recap.used_channels.toLocaleString()} different channels this year.`,
				theme: 'purple'
			});
		}

		if (recap.unique_commands >= 25) {
			candidates.push({
				score: recap.unique_commands / 25,
				title: 'Command Connoisseur',
				subtitle: `Explored ${recap.unique_commands.toLocaleString()} unique commands - you know the whole playbook.`,
				theme: 'cyber'
			});
		}

		if (recap.total_commands >= 100 && topChannelShare >= 0.75) {
			candidates.push({
				score: 1.25,
				title: 'Hometown Legend',
				subtitle: `${Math.round(topChannelShare * 100)}% of your commands were in ${recap.top_channel} - true loyalty.`,
				theme: 'purple'
			});
		}

		if (recap.total_commands >= 50 && topCommand && topCommandShare >= 0.5) {
			candidates.push({
				score: 1.2,
				title: 'One-Trick Legend',
				subtitle: `Used "${topCommand.name}" ${topCommand.count.toLocaleString()} times - why fix what isn't broken?`,
				theme: 'cyber'
			});
		}

		if (recap.total_commands >= 10 && (normalizedPeakHour <= 4 || normalizedPeakHour === 23)) {
			candidates.push({
				score: 1.1,
				title: 'Midnight Owl',
				subtitle: `Most alive at ${formatHour(recap.peak_hour)} while the rest of the world was asleep.`,
				theme: 'indigo'
			});
		}

		if (recap.total_commands >= 10 && normalizedPeakHour >= 5 && normalizedPeakHour <= 9) {
			candidates.push({
				score: 1.1,
				title: 'Dawn Patrol',
				subtitle: `First one in chat, peaking around ${formatHour(recap.peak_hour)}.`,
				theme: 'amber'
			});
		}

		if (recap.active_days >= 45 || recap.total_commands >= 300) {
			candidates.push({
				score: 1.0,
				title: 'Certified Regular',
				subtitle: `Active on ${recap.active_days} days with ${recap.total_commands.toLocaleString()} commands - a pillar of the community.`,
				theme: 'purple'
			});
		}

		candidates.sort((a, b) => b.score - a.score);

		function getChosen() {
			if (candidates[0]) return candidates[0];

			if (recap.total_commands < 20) {
				return {
					title: 'Mysterious Lurker',
					subtitle: 'Quiet in the shadows, dropping in only when it truly counts.',
					theme: 'purple' as const
				};
			} else {
				return {
					title: 'Chill Chatter',
					subtitle: 'Good vibes all year round - always a welcome sight in chat.',
					theme: 'purple' as const
				};
			}
		}

		const chosen = getChosen();

		const chips: { label: string; value: string | number }[] = [];
		if (recap.total_commands > 0) {
			chips.push({ label: 'Commands', value: recap.total_commands.toLocaleString() });
		}
		if (recap.longest_streak_days > 1) {
			chips.push({ label: 'Best Streak', value: `${recap.longest_streak_days}d` });
		}
		if (recap.total_7tv_actions > 0) {
			chips.push({ label: '7TV Actions', value: recap.total_7tv_actions.toLocaleString() });
		}
		if (recap.turtles_collected > 0 || recap.turtles_lost > 0) {
			chips.push({
				label: 'Net Turtles',
				value: `${netTurtles >= 0 ? '+' : ''}${netTurtles.toLocaleString()}`
			});
		}
		if (chips.length < 4 && recap.total_commands > 0) {
			chips.push({ label: 'Peak Hour', value: formatHour(recap.peak_hour) });
		}
		if (chips.length < 4 && recap.used_channels > 0) {
			chips.push({ label: 'Channels', value: recap.used_channels });
		}

		return {
			title: chosen.title,
			subtitle: chosen.subtitle,
			theme: chosen.theme,
			chips: chips.slice(0, 4)
		};
	}

	let slides = $derived.by<StorySlide[]>(() => {
		const list: StorySlide[] = [
			{
				id: 'user-intro',
				theme: 'purple',
				eyebrow: `${year} USER RECAP`,
				title: `Ready, ${user.display_name}?`,
				subtitle: `Let's look back at your statistics across ${year}.`
			}
		];

		if (userRecap.total_commands > 0) {
			list.push({
				id: 'user-commands-overview',
				theme: 'cyber',
				eyebrow: 'COMMAND ACTIVITY',
				title: 'You kept the bot busy.',
				stat: userRecap.total_commands.toLocaleString(),
				statLabel: 'Total Commands Executed',
				items: [
					{ label: 'Unique Commands', value: userRecap.unique_commands.toLocaleString() },
					{ label: 'Active Days', value: `${userRecap.active_days} days` },
					{ label: 'Longest Streak', value: `${userRecap.longest_streak_days} days` }
				],
				barChart: buildMonthlyChart(userRecap.monthly_command_usage)
			});
		}

		if (userRecap.top_commands?.length > 0) {
			list.push({
				id: 'user-top-commands',
				theme: 'indigo',
				eyebrow: 'FAVORITES',
				title: 'Your Go-To Commands',
				subtitle: 'Muscle memory took over on these:',
				items: userRecap.top_commands.slice(0, 5).map((cmd, idx) => ({
					label: `#${idx + 1} - ${cmd.name}`,
					value: `${cmd.count.toLocaleString()}x`
				}))
			});
		}

		if (userRecap.top_channels?.length > 0 || userRecap.top_channel) {
			list.push({
				id: 'user-top-channels',
				theme: 'purple',
				eyebrow: `ACTIVE IN ${userRecap.used_channels} CHANNELS`,
				title: 'Your Home Turf',
				stat: userRecap.top_channel,
				statLabel: `${userRecap.top_channel_commands.toLocaleString()} commands in #1 channel`,
				items: userRecap.top_channels.slice(0, 4).map((ch, idx) => ({
					label: `#${idx + 1}  ${ch.name}`,
					value: ch.count.toLocaleString()
				}))
			});
		}

		if (userRecap.total_commands > 0) {
			const items: { label: string; value: string | number }[] = [
				{ label: 'Peak Hour', value: formatHour(userRecap.peak_hour) },
				{ label: 'Favorite Day', value: userRecap.top_weekday }
			];
			if (userRecap.busiest_day?.day && !userRecap.busiest_day.day.startsWith('0001-01-01')) {
				items.push({
					label: `Busiest Date (${userRecap.busiest_day.day})`,
					value: `${userRecap.busiest_day.commands.toLocaleString()} cmds`
				});
			}

			list.push({
				id: 'user-schedule',
				theme: 'amber',
				eyebrow: 'YOUR SCHEDULE',
				title: 'Peak Chat Hours',
				subtitle: `Most active on ${userRecap.top_weekday}s around ${formatHour(userRecap.peak_hour)}.`,
				items,
				barChart: buildHourlyChart(userRecap.hourly_usage)
			});
		}

		const hasEconomy =
			userRecap.turtles_collected > 0 ||
			userRecap.turtles_robbed > 0 ||
			userRecap.turtles_lost > 0 ||
			userRecap.duels > 0 ||
			userRecap.se_redeems_count > 0;

		if (hasEconomy) {
			const netTurtles = userRecap.turtles_collected - userRecap.turtles_lost;
			list.push({
				id: 'user-turtles',
				theme: 'emerald',
				eyebrow: 'TURTLES & ECONOMY',
				title: netTurtles >= 0 ? 'Turtle Tycoon' : 'Down Bad on Turtles',
				stat: `${netTurtles >= 0 ? '+' : ''}${netTurtles.toLocaleString()}`,
				statLabel: 'Net Turtles',
				items: [
					{
						label: 'Collected / Lost',
						value: `${userRecap.turtles_collected.toLocaleString()} / ${userRecap.turtles_lost.toLocaleString()}`
					},
					{
						label: 'Robbed / Biggest Haul',
						value: `${userRecap.turtles_robbed.toLocaleString()} / ${userRecap.biggest_turtle_haul.toLocaleString()}`
					},
					...(userRecap.duels > 0
						? [
								{
									label: 'Duels',
									value: `${userRecap.duels.toLocaleString()} ${userRecap.duels === 1 ? 'duel' : 'duels'}`
								}
							]
						: []),
					...(userRecap.se_redeems_count > 0
						? [
								{
									label: 'StreamElements Redeems',
									value: `${userRecap.se_redeems_count.toLocaleString()} (${userRecap.se_points_redeemed.toLocaleString()} pts)`
								}
							]
						: []),
					...(userRecap.bets > 0
						? [
								{
									label: 'Codes Redeemed',
									value: `${userRecap.bets.toLocaleString()}`
								}
							]
						: [])
				],
				notice: 'Note: Economy data is only displayed up to June 10th.'
			});
		}

		if (userRecap.total_7tv_actions > 0) {
			const rawActions = userRecap.emote_actions as unknown;
			let emoteActionsList: { action: string; count: number }[] = [];

			if (Array.isArray(rawActions)) {
				emoteActionsList = rawActions;
			} else if (rawActions && typeof rawActions === 'object') {
				emoteActionsList = Object.entries(rawActions as Record<string, number>)
					.map(([action, count]) => ({ action, count: Number(count) || 0 }))
					.sort((a, b) => b.count - a.count);
			}

			const emoteActionsCount =
				emoteActionsList.length > 0
					? emoteActionsList.reduce((sum, item) => sum + item.count, 0)
					: typeof rawActions === 'number'
						? rawActions
						: Math.max(
								0,
								userRecap.total_7tv_actions -
									userRecap.presence_updates -
									userRecap.cosmetic_changes
							);

			const topAction = emoteActionsList[0];

			list.push({
				id: 'user-7tv',
				theme: 'cyber',
				eyebrow: '7TV CURATOR',
				title: 'Emote Meta Architect',
				stat: userRecap.total_7tv_actions.toLocaleString(),
				statLabel: 'Total 7TV Actions',
				items: [
					{
						label: 'Emote Actions',
						value: emoteActionsCount.toLocaleString()
					},
					{
						label: 'Presence Updates',
						value: userRecap.presence_updates.toLocaleString()
					},
					{
						label: 'Cosmetics Changed',
						value: userRecap.cosmetic_changes.toLocaleString()
					},
					...(userRecap.top_emote_tag
						? [{ label: 'Top Emote Tag', value: `#${userRecap.top_emote_tag}` }]
						: []),
					...(topAction
						? [{ label: `Top Action (${topAction.action})`, value: `${topAction.count}x` }]
						: [])
				]
			});
		}

		if (userRecap.sent_reminders > 0 || userRecap.received_reminders > 0) {
			const reminderItems: { label: string; value: string | number }[] = [
				{ label: 'Reminders Sent', value: userRecap.sent_reminders.toLocaleString() },
				{ label: 'Reminders Received', value: userRecap.received_reminders.toLocaleString() }
			];
			if (userRecap.top_reminder_target) {
				reminderItems.push({
					label: `Top Target - ${userRecap.top_reminder_target.username}`,
					value: `${userRecap.top_reminder_target.count}x`
				});
			}
			if (userRecap.top_reminder_sender) {
				reminderItems.push({
					label: `Top Sender - ${userRecap.top_reminder_sender.username ?? 'TurtegBot'}`,
					value: `${userRecap.top_reminder_sender.count}x`
				});
			}

			list.push({
				id: 'user-reminders',
				theme: 'indigo',
				eyebrow: 'CHAT REMINDERS',
				title: 'Never Late',
				items: reminderItems
			});
		}

		const afkCount = Math.max(0, Number(userRecap.afk_count) || 0);
		const longestAfkSeconds = Math.max(0, Number(userRecap.longest_afk_seconds) || 0);
		if (afkCount > 0 || longestAfkSeconds > 0) {
			const afkItems: { label: string; value: string | number }[] = [
				{
					label: 'Times Went AFK',
					value: `${afkCount.toLocaleString()} ${afkCount === 1 ? 'time' : 'times'}`
				}
			];
			if (longestAfkSeconds > 0) {
				afkItems.push({
					label: 'Longest AFK',
					value: formatDuration(longestAfkSeconds)
				});
			}

			list.push({
				id: 'user-afk',
				theme: 'amber',
				eyebrow: 'AFK STATS',
				title: 'Needed a Break',
				stat: longestAfkSeconds > 0 ? formatDuration(longestAfkSeconds) : afkCount.toLocaleString(),
				statLabel:
					longestAfkSeconds > 0 ? 'Longest AFK' : afkCount === 1 ? 'Time AFK' : 'Times AFK',
				items: afkItems
			});
		}

		const userTitle = computeUserTitle(userRecap);
		list.push({
			id: 'user-title',
			theme: userTitle.theme,
			eyebrow: `YOUR ${year} TITLE`,
			title: userTitle.title,
			subtitle: userTitle.subtitle,
			chips: userTitle.chips
		});

		list.push({
			id: 'user-outro',
			theme: 'purple',
			eyebrow: `${year} USER RECAP`,
			title: `Thank you, ${user.display_name}!`,
			subtitle: `We appreciate you being part of the TurtegBot Community in ${year}. Hope to see you next year!`
		});

		return list;
	});
</script>

<RecapStoryShell
	badge="{user.display_name} • {year}"
	{slides}
	resetKey="{userRecap.user_id}-{year}"
	bind:activeTheme
	{onClose}
/>
