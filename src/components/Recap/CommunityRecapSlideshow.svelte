<script lang="ts">
	import type { CommunityRecap } from '$lib/API/Models/Recap';
	import RecapStoryShell, { type ChartBar, type StorySlide } from './RecapStoryShell.svelte';

	let {
		communityRecap,
		year,
		activeTheme = $bindable('purple'),
		onClose
	}: {
		communityRecap: CommunityRecap;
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

	function safeNum(value: number | null | undefined): number {
		return typeof value === 'number' && Number.isFinite(value) ? value : 0;
	}

	function pluralize(count: number, singular: string, plural = `${singular}s`): string {
		return `${count.toLocaleString()} ${count === 1 ? singular : plural}`;
	}

	function formatHour(hour: number | null | undefined): string {
		const n = safeNum(hour);
		const normalized = ((Math.trunc(n) % 24) + 24) % 24;
		return `${String(normalized).padStart(2, '0')}:00`;
	}

	function formatDuration(totalSeconds: number | null | undefined): string {
		const secs = Math.max(0, Math.floor(safeNum(totalSeconds)));
		const days = Math.floor(secs / 86400);
		const hours = Math.floor((secs % 86400) / 3600);
		const minutes = Math.floor((secs % 3600) / 60);
		const remSecs = secs % 60;

		if (days > 0) return hours > 0 ? `${days}d ${hours}h ${minutes}m` : `${days}d ${minutes}m`;
		if (hours > 0) return minutes > 0 ? `${hours}h ${minutes}m` : `${hours}h`;
		if (minutes > 0) return `${minutes}m ${remSecs}s`;
		return `${remSecs}s`;
	}

	function hasValidDate(day: string | null | undefined): day is string {
		return Boolean(day && !day.startsWith('0001-01-01'));
	}

	function buildMonthlyChart(usage: Record<string, number> | null | undefined) {
		const entries = Object.entries(usage ?? {}).sort(([a], [b]) => Number(a) - Number(b));
		if (entries.length === 0) return undefined;
		const max = Math.max(...entries.map(([, count]) => safeNum(count)), 1);
		const bars: ChartBar[] = entries.map(([key, rawCount]) => {
			const count = safeNum(rawCount);
			const monthName = MONTH_NAMES[Number(key) - 1] ?? key;
			return {
				axisLabel: monthName[0] ?? key,
				tooltipLabel: monthName,
				count,
				pct: Math.round((count / max) * 100)
			};
		});
		return { ariaLabel: 'Monthly global command usage', bars };
	}

	function buildHourlyChart(usage: Record<string, number> | null | undefined) {
		const safeUsage = usage ?? {};
		if (Object.keys(safeUsage).length === 0) return undefined;

		const hours = Array.from({ length: 24 }, (_, h) => ({
			hour: h,
			count: safeNum(safeUsage[String(h)] ?? safeUsage[String(h).padStart(2, '0')])
		}));

		const max = Math.max(...hours.map((h) => h.count), 1);
		const bars: ChartBar[] = hours.map(({ hour, count }) => ({
			axisLabel: hour % 6 === 0 ? String(hour).padStart(2, '0') : '',
			tooltipLabel: formatHour(hour),
			count,
			pct: Math.round((count / max) * 100)
		}));

		return {
			ariaLabel: 'Hourly global command usage',
			compact: true,
			bars
		};
	}

	let slides = $derived.by<StorySlide[]>(() => {
		const totalCommands = safeNum(communityRecap.total_commands);
		const uniqueCommands = safeNum(communityRecap.unique_commands);
		const uniqueUsers = safeNum(communityRecap.unique_users);
		const activeChannels = safeNum(communityRecap.active_channels);
		const activeDays = safeNum(communityRecap.active_days);
		const turtlesCollected = safeNum(communityRecap.turtles_collected);
		const turtlesLost = safeNum(communityRecap.turtles_lost);
		const turtlesRobbed = safeNum(communityRecap.turtles_robbed);
		const biggestHaul = safeNum(communityRecap.biggest_turtle_haul);
		const duels = safeNum(communityRecap.duels);
		const cooldownResets = safeNum(communityRecap.cooldown_resets);
		const seRedeems = safeNum(communityRecap.se_redeems_count);
		const sePoints = safeNum(communityRecap.se_points_redeemed);
		const total7tv = safeNum(communityRecap.total_7tv_actions);
		const presenceUpdates = safeNum(communityRecap.presence_updates);
		const cosmeticChanges = safeNum(communityRecap.cosmetic_changes);
		const animatedPct = safeNum(communityRecap.animated_emote_pct);
		const remindersTotal = safeNum(communityRecap.reminders_total);
		const afkTotal = safeNum(communityRecap.afk_total);

		const list: StorySlide[] = [
			{
				id: 'community-intro',
				theme: 'purple',
				eyebrow: `${year} COMMUNITY RECAP`,
				title: `TurtegBot ${year}`,
				subtitle: `A global look back at everything the community accomplished together in ${year}.`
			}
		];

		if (totalCommands > 0 || uniqueUsers > 0) {
			list.push({
				id: 'community-overview',
				theme: 'cyber',
				eyebrow: 'GLOBAL ACTIVITY',
				title: 'What a year.',
				stat: totalCommands.toLocaleString(),
				statLabel: totalCommands === 1 ? 'Command Executed' : 'Total Commands Executed',
				items: [
					{ label: 'Unique Commands', value: uniqueCommands.toLocaleString() },
					{ label: 'Unique Chatters', value: uniqueUsers.toLocaleString() },
					{ label: 'Active Channels', value: activeChannels.toLocaleString() },
					{ label: 'Active Days', value: pluralize(activeDays, 'day') }
				],
				barChart: buildMonthlyChart(communityRecap.monthly_command_usage)
			});
		}

		const topChannels = (communityRecap.top_channels ?? []).filter(
			(ch) => ch && ch.name && safeNum(ch.count) > 0
		);
		if (topChannels.length > 0) {
			list.push({
				id: 'community-top-channels',
				theme: 'purple',
				eyebrow: 'TOP CHANNELS',
				title: 'Where Chat Lived',
				stat: topChannels[0].name,
				statLabel: `${pluralize(safeNum(topChannels[0].count), 'command')} in #1 channel`,
				items: topChannels.slice(0, 5).map((ch, idx) => ({
					label: `#${idx + 1}  ${ch.name}`,
					value: safeNum(ch.count).toLocaleString()
				}))
			});
		}

		const topUsers = (communityRecap.top_users ?? []).filter((u) => u && safeNum(u.uses) > 0);
		if (topUsers.length > 0) {
			list.push({
				id: 'community-top-users',
				theme: 'crimson',
				eyebrow: 'LEADERBOARD',
				title: 'Top Chatters',
				subtitle: 'The biggest TurtegBot power users this year:',
				items: topUsers.slice(0, 5).map((u, idx) => ({
					label: `#${idx + 1} - ${u.username || u.user_id || 'Unknown'}`,
					value: `${safeNum(u.uses).toLocaleString()}x`
				}))
			});
		}

		const topStreakUsers = (communityRecap.top_streak_users ?? []).filter(
			(u) => u && safeNum(u.uses) > 0
		);
		if (topStreakUsers.length > 0) {
			const leader = topStreakUsers[0];
			list.push({
				id: 'community-top-streaks',
				theme: 'amber',
				eyebrow: 'DEDICATION',
				title: 'Longest Bot Streak',
				stat: leader.username || leader.user_id || 'Unknown',
				statLabel: `${pluralize(safeNum(leader.uses), 'day')} in a row`,
				items: topStreakUsers.slice(0, 5).map((u, idx) => ({
					label: `#${idx + 1} - ${u.username || u.user_id || 'Unknown'}`,
					value: pluralize(safeNum(u.uses), 'day')
				}))
			});
		}

		const topActiveDaysUsers = (communityRecap.top_active_days_users ?? []).filter(
			(u) => u && safeNum(u.uses) > 0
		);
		if (topActiveDaysUsers.length > 0) {
			const topUses = safeNum(topActiveDaysUsers[0].uses);
			const leaders = topActiveDaysUsers.filter((u) => safeNum(u.uses) === topUses);
			const leaderNames = leaders.map((u) => u.username || u.user_id || 'Unknown');

			let currentRank = 1;
			const items = topActiveDaysUsers.slice(0, 5).map((u, idx, arr) => {
				if (idx > 0 && safeNum(u.uses) !== safeNum(arr[idx - 1].uses)) {
					currentRank = idx + 1;
				}
				return {
					label: `#${currentRank} - ${u.username || u.user_id || 'Unknown'}`,
					value: pluralize(safeNum(u.uses), 'day')
				};
			});

			list.push({
				id: 'community-top-active-days',
				theme: 'purple',
				eyebrow: 'ALWAYS HERE',
				title: 'Most Active Days',
				stat: leaderNames.join(' & '),
				statLabel: `Active on ${pluralize(topUses, 'day')}`,
				items
			});
		}

		const topCommands = (communityRecap.top_commands ?? []).filter(
			(cmd) => cmd && cmd.name && safeNum(cmd.count) > 0
		);
		if (topCommands.length > 0) {
			list.push({
				id: 'community-top-commands',
				theme: 'indigo',
				eyebrow: 'MOST USED',
				title: 'Community Favorites',
				subtitle: 'Commands everyone kept reaching for:',
				items: topCommands.slice(0, 5).map((cmd, idx) => ({
					label: `#${idx + 1} - ${cmd.name}`,
					value: `${safeNum(cmd.count).toLocaleString()}x`
				}))
			});
		}

		const hourlyChart = buildHourlyChart(communityRecap.hourly_usage);
		if (
			totalCommands > 0 &&
			(hourlyChart || communityRecap.top_weekday || communityRecap.peak_hour !== null)
		) {
			const items: { label: string; value: string | number }[] = [];
			if (communityRecap.peak_hour !== null && communityRecap.peak_hour !== undefined) {
				items.push({ label: 'Peak Hour (UTC)', value: formatHour(communityRecap.peak_hour) });
			}
			if (communityRecap.top_weekday) {
				items.push({ label: 'Favorite Day', value: communityRecap.top_weekday });
			}
			if (
				hasValidDate(communityRecap.busiest_day?.day) &&
				safeNum(communityRecap.busiest_day?.commands) > 0
			) {
				items.push({
					label: `Busiest Date (${communityRecap.busiest_day.day})`,
					value: pluralize(safeNum(communityRecap.busiest_day.commands), 'cmd')
				});
			}

			const subtitleParts: string[] = [];
			if (communityRecap.top_weekday) subtitleParts.push(`on ${communityRecap.top_weekday}s`);
			if (communityRecap.peak_hour !== null && communityRecap.peak_hour !== undefined) {
				subtitleParts.push(`around ${formatHour(communityRecap.peak_hour)} UTC`);
			}

			list.push({
				id: 'community-schedule',
				theme: 'amber',
				eyebrow: 'GLOBAL SCHEDULE',
				title: 'Peak Chat Hours',
				subtitle: subtitleParts.length > 0 ? `Most active ${subtitleParts.join(' ')}.` : undefined,
				items: items.length > 0 ? items : undefined,
				barChart: hourlyChart
			});
		}

		const hasEconomy =
			turtlesCollected > 0 ||
			turtlesLost > 0 ||
			turtlesRobbed > 0 ||
			duels > 0 ||
			cooldownResets > 0 ||
			seRedeems > 0;

		if (hasEconomy) {
			const econItems: { label: string; value: string | number }[] = [];
			if (turtlesCollected > 0 || turtlesLost > 0) {
				econItems.push({
					label: 'Collected / Lost',
					value: `${turtlesCollected.toLocaleString()} / ${turtlesLost.toLocaleString()}`
				});
			}
			if (turtlesRobbed > 0 || biggestHaul > 0) {
				econItems.push({
					label: 'Robbed / Biggest Haul',
					value: `${turtlesRobbed.toLocaleString()} / ${biggestHaul.toLocaleString()}`
				});
			}
			if (duels > 0) {
				econItems.push({ label: 'Duels Completed', value: pluralize(duels, 'duel') });
			}
			if (cooldownResets > 0) {
				econItems.push({
					label: 'Cooldown Resets',
					value: cooldownResets.toLocaleString()
				});
			}
			if (seRedeems > 0) {
				econItems.push({
					label: 'StreamElements Redeems',
					value: `${seRedeems.toLocaleString()} (${sePoints.toLocaleString()} pts)`
				});
			}

			list.push({
				id: 'community-economy',
				theme: 'emerald',
				eyebrow: 'TURTLES & ECONOMY',
				title: 'Shell Economy',
				stat: turtlesCollected.toLocaleString(),
				statLabel: 'Total Turtles Collected',
				items: econItems,
				notice: 'Note: Economy data is only displayed up to June 10th.'
			});
		}

		const topCollectors = (communityRecap.top_turtle_collectors ?? []).filter(
			(u) => u && safeNum(u.uses) > 0
		);
		if (topCollectors.length > 0) {
			const leader = topCollectors[0];
			list.push({
				id: 'community-top-collectors',
				theme: 'emerald',
				eyebrow: 'SHELL TYCOONS',
				title: 'Top Turtle Collectors',
				stat: leader.username || leader.user_id || 'Unknown',
				statLabel: `${pluralize(safeNum(leader.uses), 'turtle')} collected`,
				items: topCollectors.slice(0, 5).map((u, idx) => ({
					label: `#${idx + 1} - ${u.username || u.user_id || 'Unknown'}`,
					value: safeNum(u.uses).toLocaleString()
				})),
				notice: 'Note: Economy data is only displayed up to June 10th.'
			});
		}

		const topRobbers = (communityRecap.top_turtle_robbers ?? []).filter(
			(u) => u && safeNum(u.uses) > 0
		);
		if (topRobbers.length > 0) {
			const leader = topRobbers[0];
			list.push({
				id: 'community-top-robbers',
				theme: 'crimson',
				eyebrow: 'MOST WANTED',
				title: 'Top Shell Outlaws',
				stat: leader.username || leader.user_id || 'Unknown',
				statLabel: `${pluralize(safeNum(leader.uses), 'turtle')} stolen`,
				items: topRobbers.slice(0, 5).map((u, idx) => ({
					label: `#${idx + 1} - ${u.username || u.user_id || 'Unknown'}`,
					value: safeNum(u.uses).toLocaleString()
				})),
				notice: 'Note: Economy data is only displayed up to June 10th.'
			});
		}

		if (total7tv > 0) {
			const ea = communityRecap.emote_actions;
			const emoteBreakdown = [
				{ label: 'add', value: safeNum(ea?.add) },
				{ label: 'remove', value: safeNum(ea?.remove) },
				{ label: 'alias', value: safeNum(ea?.alias) },
				{ label: 'replace', value: safeNum(ea?.replace) },
				{ label: 'yoink', value: safeNum(ea?.yoink) }
			].filter((x) => x.value > 0);
			const totalEmoteActions = emoteBreakdown.reduce((sum, x) => sum + x.value, 0);

			const items: { label: string; value: string | number }[] = [
				{ label: 'Emote Actions', value: totalEmoteActions.toLocaleString() },
				{ label: 'Presence Updates', value: presenceUpdates.toLocaleString() },
				{ label: 'Cosmetic Changes', value: cosmeticChanges.toLocaleString() }
			];
			if (animatedPct > 0) {
				items.push({ label: 'Animated Emotes Added', value: `${animatedPct.toFixed(1)}%` });
			}
			if (communityRecap.top_emote_tag) {
				items.push({ label: 'Top Emote Tag', value: `#${communityRecap.top_emote_tag}` });
			}

			list.push({
				id: 'community-7tv',
				theme: 'cyber',
				eyebrow: '7TV CURATORS',
				title: 'Global Emote Meta',
				stat: total7tv.toLocaleString(),
				statLabel: total7tv === 1 ? '7TV Action' : 'Total 7TV Actions',
				items,
				chips: emoteBreakdown.length > 0 ? emoteBreakdown : undefined
			});
		}

		const top7tvUsers = (communityRecap.top_7tv_users ?? []).filter(
			(u) => u && safeNum(u.uses) > 0
		);
		if (top7tvUsers.length > 0) {
			const leader = top7tvUsers[0];
			list.push({
				id: 'community-top-7tv-users',
				theme: 'cyber',
				eyebrow: 'EMOTE ARCHITECTS',
				title: 'Top 7TV Curators',
				stat: leader.username || leader.user_id || 'Unknown',
				statLabel: pluralize(safeNum(leader.uses), '7TV action'),
				items: top7tvUsers.slice(0, 5).map((u, idx) => ({
					label: `#${idx + 1} - ${u.username || u.user_id || 'Unknown'}`,
					value: `${safeNum(u.uses).toLocaleString()}x`
				}))
			});
		}

		if (remindersTotal > 0) {
			const reminderItems: { label: string; value: string | number }[] = [
				{ label: 'Total Reminders', value: remindersTotal.toLocaleString() }
			];
			if (
				communityRecap.reminders_top_sender?.username &&
				safeNum(communityRecap.reminders_top_sender.count) > 0
			) {
				reminderItems.push({
					label: `Top Sender - ${communityRecap.reminders_top_sender.username}`,
					value: `${safeNum(communityRecap.reminders_top_sender.count).toLocaleString()}x`
				});
			}
			if (
				communityRecap.reminders_top_receiver?.username &&
				safeNum(communityRecap.reminders_top_receiver.count) > 0
			) {
				reminderItems.push({
					label: `Top Receiver - ${communityRecap.reminders_top_receiver.username}`,
					value: `${safeNum(communityRecap.reminders_top_receiver.count).toLocaleString()}x`
				});
			}

			list.push({
				id: 'community-reminders',
				theme: 'indigo',
				eyebrow: 'CHAT REMINDERS',
				title: 'Never Late',
				items: reminderItems
			});
		}

		const topLongestAfks = (communityRecap.top_longest_afks ?? []).filter(
			(u) => u && safeNum(u.uses) > 0
		);
		if (afkTotal > 0 || topLongestAfks.length > 0) {
			const leader = topLongestAfks[0];
			list.push({
				id: 'community-afk',
				theme: 'amber',
				eyebrow: 'AFK STATS',
				title: leader ? 'Longest AFK' : 'AFK Activity',
				subtitle:
					afkTotal > 0
						? `${pluralize(afkTotal, 'AFK')} logged across the community in ${year}.`
						: undefined,
				stat: leader ? leader.username || leader.user_id || 'Unknown' : afkTotal.toLocaleString(),
				statLabel: leader
					? `Longest AFK • ${formatDuration(leader.uses)}`
					: afkTotal === 1
						? 'Total AFK'
						: 'Total AFKs',
				items:
					topLongestAfks.length > 0
						? topLongestAfks.slice(0, 5).map((u, idx) => ({
								label: `#${idx + 1} - ${u.username || u.user_id || 'Unknown'}`,
								value: formatDuration(u.uses)
							}))
						: undefined
			});
		}

		list.push({
			id: 'community-outro',
			theme: 'purple',
			eyebrow: `${year} COMMUNITY RECAP`,
			title: 'Thank you, everyone!',
			subtitle: `Thanks for being part of TurtegBot in ${year}. We hope to see you next year!`
		});

		return list;
	});
</script>

<RecapStoryShell
	badge="Community • {year}"
	{slides}
	resetKey="community-{year}"
	bind:activeTheme
	{onClose}
/>
