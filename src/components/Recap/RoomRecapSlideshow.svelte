<script lang="ts">
	import type { RoomRecap } from '$lib/API/Models/Recap';
	import RecapStoryShell, { type ChartBar, type StorySlide } from './RecapStoryShell.svelte';

	let {
		roomRecap,
		roomName,
		year,
		activeTheme = $bindable('purple'),
		onClose
	}: {
		roomRecap: RoomRecap;
		roomName?: string;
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
		return { ariaLabel: 'Monthly command usage', bars };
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
			ariaLabel: 'Hourly command usage',
			compact: true,
			bars
		};
	}

	interface RoomTitleResult {
		title: string;
		subtitle: string;
		theme: StorySlide['theme'];
		chips: { label: string; value: string | number }[];
	}

	function computeRoomTitle(recap: RoomRecap): RoomTitleResult {
		const totalCommands = safeNum(recap.total_commands);
		const uniqueUsers = safeNum(recap.unique_users);
		const total7tv = safeNum(recap.total_7tv_actions);
		const modActions = safeNum(recap.mod_actions);
		const reminders = safeNum(recap.reminders_total);
		const activeDays = safeNum(recap.active_days);
		const normalizedPeak =
			recap.peak_hour !== null && recap.peak_hour !== undefined
				? ((Math.trunc(safeNum(recap.peak_hour)) % 24) + 24) % 24
				: null;

		type Candidate = {
			score: number;
			title: string;
			subtitle: string;
			theme: StorySlide['theme'];
		};

		const candidates: Candidate[] = [];

		if (totalCommands >= 10000) {
			candidates.push({
				score: totalCommands / 10000,
				title: 'Command Powerhouse',
				subtitle: `${pluralize(totalCommands, 'command')} fired off - chat never slept here.`,
				theme: 'crimson'
			});
		}
		if (total7tv >= 500) {
			candidates.push({
				score: total7tv / 500,
				title: 'Emote Foundry',
				subtitle: `${pluralize(total7tv, '7TV action')} forged the channel's emote meta.`,
				theme: 'cyber'
			});
		}
		if (modActions >= 50) {
			candidates.push({
				score: modActions / 50,
				title: 'Orderly Tavern',
				subtitle: `${pluralize(modActions, 'mod action')} kept chat sharp all year.`,
				theme: 'amber'
			});
		}
		if (reminders >= 200) {
			candidates.push({
				score: reminders / 200,
				title: 'Forget-Me-Not Lounge',
				subtitle: `${pluralize(reminders, 'reminder')} passed around between regulars.`,
				theme: 'indigo'
			});
		}
		if (uniqueUsers >= 100) {
			candidates.push({
				score: uniqueUsers / 100,
				title: 'Bustling Square',
				subtitle: `${pluralize(uniqueUsers, 'unique chatter')} stopped by to use the bot.`,
				theme: 'purple'
			});
		}
		if (totalCommands >= 100 && normalizedPeak !== null && (normalizedPeak <= 4 || normalizedPeak === 23)) {
			candidates.push({
				score: 1.1,
				title: 'After-Hours Hangout',
				subtitle: `Most active around ${formatHour(normalizedPeak)} UTC when the night owls come out.`,
				theme: 'indigo'
			});
		}
		if (activeDays >= 100 || totalCommands >= 500) {
			candidates.push({
				score: 1.0,
				title: 'Community Staple',
				subtitle: `Active across ${pluralize(activeDays, 'day')} with ${pluralize(totalCommands, 'command')}.`,
				theme: 'purple'
			});
		}

		candidates.sort((a, b) => b.score - a.score);

		const chosen = candidates[0] ?? {
			title: 'Cozy Corner',
			subtitle: 'Small, chill, and always good vibes in chat.',
			theme: 'purple' as const
		};

		const chips: { label: string; value: string | number }[] = [];
		if (totalCommands > 0) chips.push({ label: 'Commands', value: totalCommands.toLocaleString() });
		if (uniqueUsers > 0) chips.push({ label: 'Chatters', value: uniqueUsers.toLocaleString() });
		if (total7tv > 0) chips.push({ label: '7TV', value: total7tv.toLocaleString() });
		if (activeDays > 0) chips.push({ label: 'Active Days', value: activeDays.toLocaleString() });
		if (chips.length < 4 && reminders > 0) {
			chips.push({ label: 'Reminders', value: reminders.toLocaleString() });
		}

		return {
			title: chosen.title,
			subtitle: chosen.subtitle,
			theme: chosen.theme,
			chips: chips.slice(0, 4)
		};
	}

	let displayName = $derived(roomName || roomRecap.room_name || `Room #${roomRecap.room_id}`);

	let slides = $derived.by<StorySlide[]>(() => {
		const totalCommands = safeNum(roomRecap.total_commands);
		const uniqueCommands = safeNum(roomRecap.unique_commands);
		const uniqueUsers = safeNum(roomRecap.unique_users);
		const activeDays = safeNum(roomRecap.active_days);
		const total7tv = safeNum(roomRecap.total_7tv_actions);
		const presenceUpdates = safeNum(roomRecap.presence_updates);
		const cosmeticChanges = safeNum(roomRecap.cosmetic_changes);
		const animatedPct = safeNum(roomRecap.animated_emote_pct);
		const modActions = safeNum(roomRecap.mod_actions);
		const titleUpdates = safeNum(roomRecap.title_updates);
		const gameUpdates = safeNum(roomRecap.game_updates);
		const remindersTotal = safeNum(roomRecap.reminders_total);

		const list: StorySlide[] = [
			{
				id: 'room-intro',
				theme: 'purple',
				eyebrow: `${year} CHANNEL RECAP`,
				title: displayName,
				subtitle: `Let's look back at how your community used TurtegBot in ${year}.`
			}
		];

		if (totalCommands > 0 || uniqueUsers > 0) {
			list.push({
				id: 'room-commands-overview',
				theme: 'cyber',
				eyebrow: 'CHANNEL ACTIVITY',
				title: 'Chat kept the bot busy.',
				stat: totalCommands.toLocaleString(),
				statLabel: totalCommands === 1 ? 'Command Executed' : 'Total Commands Executed',
				items: [
					{ label: 'Unique Commands', value: uniqueCommands.toLocaleString() },
					{ label: 'Unique Chatters', value: uniqueUsers.toLocaleString() },
					{ label: 'Active Days', value: pluralize(activeDays, 'day') }
				],
				barChart: buildMonthlyChart(roomRecap.monthly_command_usage)
			});
		}

		const topUsers = (roomRecap.top_users ?? []).filter((u) => u && safeNum(u.uses) > 0);
		if (topUsers.length > 0) {
			list.push({
				id: 'room-top-users',
				theme: 'purple',
				eyebrow: 'MVP CHATTERS',
				title: 'Top Bot Users',
				subtitle: 'The regulars who kept commands flying:',
				items: topUsers.slice(0, 5).map((u, idx) => ({
					label: `#${idx + 1} - ${u.username || u.user_id || 'Unknown'}`,
					value: `${safeNum(u.uses).toLocaleString()}x`
				}))
			});
		}

		const topCommands = (roomRecap.top_commands ?? []).filter((c) => c && c.name && safeNum(c.count) > 0);
		if (topCommands.length > 0) {
			list.push({
				id: 'room-top-commands',
				theme: 'indigo',
				eyebrow: 'FAVORITES',
				title: 'Go-To Commands',
				subtitle: 'The channel muscle memory:',
				items: topCommands.slice(0, 5).map((cmd, idx) => ({
					label: `#${idx + 1} - ${cmd.name}`,
					value: `${safeNum(cmd.count).toLocaleString()}x`
				}))
			});
		}

		const hourlyChart = buildHourlyChart(roomRecap.hourly_usage);
		if (totalCommands > 0 && (hourlyChart || roomRecap.top_weekday || roomRecap.peak_hour !== null)) {
			const items: { label: string; value: string | number }[] = [];
			if (roomRecap.peak_hour !== null && roomRecap.peak_hour !== undefined) {
				items.push({ label: 'Peak Hour (UTC)', value: formatHour(roomRecap.peak_hour) });
			}
			if (roomRecap.top_weekday) {
				items.push({ label: 'Favorite Day', value: roomRecap.top_weekday });
			}
			if (hasValidDate(roomRecap.busiest_day?.day) && safeNum(roomRecap.busiest_day?.commands) > 0) {
				items.push({
					label: `Busiest Date (${roomRecap.busiest_day.day})`,
					value: pluralize(safeNum(roomRecap.busiest_day.commands), 'cmd')
				});
			}

			const subtitleParts: string[] = [];
			if (roomRecap.top_weekday) subtitleParts.push(`on ${roomRecap.top_weekday}s`);
			if (roomRecap.peak_hour !== null && roomRecap.peak_hour !== undefined) {
				subtitleParts.push(`around ${formatHour(roomRecap.peak_hour)} UTC`);
			}

			list.push({
				id: 'room-schedule',
				theme: 'amber',
				eyebrow: 'CHANNEL SCHEDULE',
				title: 'Peak Chat Hours',
				subtitle:
					subtitleParts.length > 0 ? `Most active ${subtitleParts.join(' ')}.` : undefined,
				items: items.length > 0 ? items : undefined,
				barChart: hourlyChart
			});
		}

		if (total7tv > 0) {
			const ea = roomRecap.emote_actions;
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
			if (roomRecap.top_emote_tag) {
				items.push({ label: 'Top Emote Tag', value: `#${roomRecap.top_emote_tag}` });
			}

			list.push({
				id: 'room-7tv',
				theme: 'cyber',
				eyebrow: '7TV ACTIVITY',
				title: 'Emote Culture',
				stat: total7tv.toLocaleString(),
				statLabel: total7tv === 1 ? '7TV Action' : 'Total 7TV Actions',
				items,
				chips: emoteBreakdown.length > 0 ? emoteBreakdown : undefined
			});
		}

		const hasOps = modActions > 0 || titleUpdates > 0 || gameUpdates > 0;
		if (hasOps) {
			const opsItems: { label: string; value: string | number }[] = [];
			if (titleUpdates > 0) {
				opsItems.push({ label: 'Title Updates', value: titleUpdates.toLocaleString() });
			}
			if (gameUpdates > 0) {
				opsItems.push({ label: 'Game Updates', value: gameUpdates.toLocaleString() });
			}
			if (modActions > 0) {
				opsItems.push({ label: 'Mod & Privilege Actions', value: modActions.toLocaleString() });
			}

			const totalOps = modActions + titleUpdates + gameUpdates;
			list.push({
				id: 'room-ops',
				theme: 'amber',
				eyebrow: 'CHANNEL OPS',
				title: 'Behind the Scenes',
				stat: totalOps.toLocaleString(),
				statLabel: totalOps === 1 ? 'Channel Action' : 'Total Channel Actions',
				items: opsItems
			});
		}

		if (remindersTotal > 0) {
			const reminderItems: { label: string; value: string | number }[] = [
				{ label: 'Total Reminders', value: remindersTotal.toLocaleString() }
			];
			if (roomRecap.reminders_top_sender?.username && safeNum(roomRecap.reminders_top_sender.count) > 0) {
				reminderItems.push({
					label: `Top Sender - ${roomRecap.reminders_top_sender.username}`,
					value: `${safeNum(roomRecap.reminders_top_sender.count).toLocaleString()}x`
				});
			}
			if (
				roomRecap.reminders_top_receiver?.username &&
				safeNum(roomRecap.reminders_top_receiver.count) > 0
			) {
				reminderItems.push({
					label: `Top Receiver - ${roomRecap.reminders_top_receiver.username}`,
					value: `${safeNum(roomRecap.reminders_top_receiver.count).toLocaleString()}x`
				});
			}

			list.push({
				id: 'room-reminders',
				theme: 'indigo',
				eyebrow: 'CHAT REMINDERS',
				title: 'Never Late',
				items: reminderItems
			});
		}

		const roomTitle = computeRoomTitle(roomRecap);
		list.push({
			id: 'room-title',
			theme: roomTitle.theme,
			eyebrow: `${year} CHANNEL TITLE`,
			title: roomTitle.title,
			subtitle: roomTitle.subtitle,
			chips: roomTitle.chips.length > 0 ? roomTitle.chips : undefined
		});

		list.push({
			id: 'room-outro',
			theme: 'purple',
			eyebrow: `${year} CHANNEL RECAP`,
			title: `Thank you, ${displayName}!`,
			subtitle: `We appreciate you and your chat being part of the TurtegBot Community in ${year}.`
		});

		return list;
	});
</script>

<RecapStoryShell
	badge="{displayName} • {year}"
	{slides}
	resetKey="room-{roomRecap.room_id}-{year}"
	bind:activeTheme
	{onClose}
/>
