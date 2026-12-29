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
				]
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
					label: `Top Sender - ${userRecap.top_reminder_sender.username}`,
					value: `${userRecap.top_reminder_sender.count}x`
				});
			}

			list.push({
				id: 'user-reminders',
				theme: 'indigo',
				eyebrow: 'CHAT REMINDERS',
				title: 'Never Forget',
				items: reminderItems
			});
		}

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
