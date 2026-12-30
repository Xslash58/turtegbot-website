<script lang="ts">
	import type { CommunityRecap, Recap, RoomRecap } from '$lib/API/Models/Recap';
	import type { SearchUser, User } from '$lib/API/Models/Users';
	import {
		GetCommunityRecap,
		GetRoomRecap,
		GetUserRecap,
		PostViewedUserRecap
	} from '$lib/API/Recap';
	import { myUser } from '$lib/stores/userStore';
	import { onMount } from 'svelte';
	import LoadingIndicator from '$components/LoadingIndicator.svelte';
	import { goto } from '$app/navigation';
	import UserSearch from '$components/users/UserSearch.svelte';
	import { GetUserPage } from '$lib/API/Users';
	import { confirmationDialog, feedbackDialog } from '$lib/stores/modalStore';
	import { page } from '$app/state';
	import Button from '$components/Button.svelte';
	import UserRecapSlideshow from '$components/Recap/UserRecapSlideshow.svelte';
	import RoomRecapSlideshow from '$components/Recap/RoomRecapSlideshow.svelte';
	import CommunityRecapSlideshow from '$components/Recap/CommunityRecapSlideshow.svelte';
	import type { StorySlide } from '$components/Recap/RecapStoryShell.svelte';

	let user: User | null = $state(null);
	let viewUser: User | null = $state(null);
	let userRecap: Recap | null = $state(null);
	let roomRecap: RoomRecap | null = $state(null);
	let communityRecap: CommunityRecap | null = $state(null);

	let activeTheme = $state<StorySlide['theme']>('purple');
	let activeUser = $derived<User | null>(viewUser ?? user);

	let year = $state(page.params.year ?? new Date().getFullYear().toString());
	let isLoading = $state(true);
	let category = $state(-1);
	let requestSeq = 0;
	let fireworksCanvas: HTMLCanvasElement | null = $state(null);

	function startFireworks(canvas: HTMLCanvasElement): () => void {
		const ctx = canvas.getContext('2d');
		if (!ctx) return () => {};

		const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		const COLORS = ['#fde047', '#f59e0b', '#f472b6', '#38bdf8', '#a78bfa', '#34d399', '#ffffff'];

		interface Rocket {
			x: number;
			y: number;
			vx: number;
			vy: number;
			targetY: number;
			color: string;
			trail: { x: number; y: number }[];
		}

		interface Spark {
			x: number;
			y: number;
			vx: number;
			vy: number;
			alpha: number;
			decay: number;
			size: number;
			color: string;
			twinkle: boolean;
			trail: { x: number; y: number }[];
		}

		let width = 0;
		let height = 0;
		let dpr = 1;
		const rockets: Rocket[] = [];
		const sparks: Spark[] = [];

		function resize() {
			const rect = canvas.getBoundingClientRect();
			dpr = Math.min(window.devicePixelRatio || 1, 2);
			width = Math.max(1, rect.width);
			height = Math.max(1, rect.height);
			canvas.width = Math.floor(width * dpr);
			canvas.height = Math.floor(height * dpr);
			ctx!.setTransform(dpr, 0, 0, dpr, 0, 0);
		}

		function spawnRocket() {
			const color = COLORS[Math.floor(Math.random() * COLORS.length)];
			const startX = width * (0.08 + Math.random() * 0.84);
			rockets.push({
				x: startX,
				y: height + 6,
				vx: (Math.random() - 0.5) * 1.4,
				vy: -(4.2 + Math.random() * 2.4),
				targetY: height * (0.18 + Math.random() * 0.42),
				color,
				trail: []
			});
		}

		function explode(x: number, y: number, primaryColor: string) {
			const secondaryColor = COLORS[Math.floor(Math.random() * COLORS.length)];
			const count = 26 + Math.floor(Math.random() * 16);
			for (let i = 0; i < count; i++) {
				const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.2;
				const speed = 1.1 + Math.random() * 3.1;
				sparks.push({
					x,
					y,
					vx: Math.cos(angle) * speed,
					vy: Math.sin(angle) * speed,
					alpha: 1,
					decay: 0.014 + Math.random() * 0.014,
					size: 1.4 + Math.random() * 1.8,
					color: i % 3 === 0 ? secondaryColor : primaryColor,
					twinkle: Math.random() < 0.35,
					trail: [{ x, y }]
				});
			}
		}

		resize();
		const observer = new ResizeObserver(resize);
		observer.observe(canvas);

		if (reducedMotion) {
			for (let i = 0; i < 4; i++) {
				explode(
					width * (0.15 + i * 0.23),
					height * (0.28 + (i % 2) * 0.22),
					COLORS[i % COLORS.length]
				);
			}
			for (const s of sparks) {
				ctx.globalAlpha = 0.75;
				ctx.fillStyle = s.color;
				ctx.beginPath();
				ctx.arc(s.x + s.vx * 12, s.y + s.vy * 12, s.size, 0, Math.PI * 2);
				ctx.fill();
			}
			ctx.globalAlpha = 1;
			return () => observer.disconnect();
		}

		let rafId = 0;
		let lastFrame = 0;
		let lastTrailSample = 0;
		let lastSpawn = 0;
		let nextInterval = 420;

		// Kick off a couple of fireworks right away
		spawnRocket();
		const initialSpawnTimer = window.setTimeout(spawnRocket, 260);

		function frame(now: number) {
			if (lastFrame === 0) lastFrame = now;
			const elapsedMs = now - lastFrame;
			lastFrame = now;
			// Normalize to 60fps baseline and clamp large gaps (e.g. background tab)
			const dt = Math.min(Math.max(elapsedMs / (1000 / 60), 0.05), 3);

			const sampleTrail = now - lastTrailSample >= 16;
			if (sampleTrail) lastTrailSample = now;

			ctx!.globalCompositeOperation = 'source-over';
			ctx!.clearRect(0, 0, width, height);
			ctx!.globalCompositeOperation = 'lighter';

			if (now - lastSpawn >= nextInterval && rockets.length < 6) {
				spawnRocket();
				lastSpawn = now;
				nextInterval = 450 + Math.random() * 650;
			}

			for (let i = rockets.length - 1; i >= 0; i--) {
				const r = rockets[i];
				if (sampleTrail) {
					r.trail.push({ x: r.x, y: r.y });
					if (r.trail.length > 7) r.trail.shift();
				}

				r.x += r.vx * dt;
				r.y += r.vy * dt;
				r.vy += 0.045 * dt;

				// Draw glowing rocket trail
				for (let t = 0; t < r.trail.length; t++) {
					const pt = r.trail[t];
					const ratio = (t + 1) / r.trail.length;
					ctx!.globalAlpha = ratio * 0.7;
					ctx!.fillStyle = '#fde68a';
					ctx!.beginPath();
					ctx!.arc(pt.x, pt.y, 1.8 * ratio, 0, Math.PI * 2);
					ctx!.fill();
				}

				ctx!.globalAlpha = 1;
				ctx!.fillStyle = '#ffffff';
				ctx!.beginPath();
				ctx!.arc(r.x, r.y, 2.2, 0, Math.PI * 2);
				ctx!.fill();

				if (r.y <= r.targetY || r.vy >= -0.6) {
					explode(r.x, r.y, r.color);
					rockets.splice(i, 1);
				}
			}

			const drag = Math.pow(0.975, dt);

			for (let i = sparks.length - 1; i >= 0; i--) {
				const s = sparks[i];
				if (sampleTrail) {
					s.trail.push({ x: s.x, y: s.y });
					if (s.trail.length > 9) s.trail.shift();
				}

				s.vx *= drag;
				s.vy = s.vy * drag + 0.04 * dt;
				s.x += s.vx * dt;
				s.y += s.vy * dt;
				s.alpha -= s.decay * dt;

				if (s.alpha <= 0) {
					sparks.splice(i, 1);
					continue;
				}

				const flicker = s.twinkle && Math.random() < 0.35 ? 0.35 : 1;
				const a = Math.max(0, s.alpha * flicker);

				// Draw smooth fading trail for each spark
				ctx!.strokeStyle = s.color;
				ctx!.lineCap = 'round';
				for (let t = 1; t < s.trail.length; t++) {
					const ratio = t / s.trail.length;
					ctx!.globalAlpha = a * ratio * 0.55;
					ctx!.lineWidth = Math.max(0.6, s.size * ratio);
					ctx!.beginPath();
					ctx!.moveTo(s.trail[t - 1].x, s.trail[t - 1].y);
					ctx!.lineTo(s.trail[t].x, s.trail[t].y);
					ctx!.stroke();
				}

				ctx!.globalAlpha = a;
				ctx!.fillStyle = s.color;
				ctx!.beginPath();
				ctx!.arc(s.x, s.y, s.size, 0, Math.PI * 2);
				ctx!.fill();
			}

			ctx!.globalAlpha = 1;
			rafId = requestAnimationFrame(frame);
		}

		rafId = requestAnimationFrame(frame);

		return () => {
			cancelAnimationFrame(rafId);
			clearTimeout(initialSpawnTimer);
			observer.disconnect();
		};
	}

	myUser.subscribe((value) => {
		if (value) user = value;
		if (value && window && !viewUser) {
			getRecaps(value);
		}
	});

	onMount(() => {
		console.log('Recap page mounted');

		if (!import.meta.env.VITE_RECAPS || import.meta.env.VITE_RECAPS == '0') {
			goto('/');
			return;
		}

		GetCommunityRecap(year).then((recap) => {
			communityRecap = recap;
			console.log('Community Recap:', communityRecap);
		});

		isLoading = false;

		if (fireworksCanvas) {
			return startFireworks(fireworksCanvas);
		}
	});

	function getRecaps(targetUser: User) {
		const seq = ++requestSeq;
		userRecap = null;
		roomRecap = null;

		GetUserRecap(targetUser.id, year).then((recap) => {
			if (seq !== requestSeq) return;
			userRecap = recap;
			console.log('User Recap:', userRecap);
			isLoading = false;
		});
		const roomId = targetUser.roomIds?.['TWITCH'];
		if (roomId) {
			GetRoomRecap(roomId, year).then((recap) => {
				if (seq !== requestSeq) return;
				roomRecap = recap;
				console.log('Room Recap:', roomRecap);
			});
		}
	}

	async function getRecapsBySearch(suser: SearchUser | null) {
		category = -1;
		if (!suser) {
			viewUser = null;
			if (user) getRecaps(user);
			return;
		}
		let userPage = await GetUserPage(suser.ID + '');
		if (userPage && userPage.user) {
			viewUser = userPage.user;
			getRecaps(userPage.user);
		} else {
			requestSeq++;
			confirmationDialog.set({
				text: 'The selected user did not login to this website yet, so no Recap is available.',
				visible: true
			});
			userRecap = null;
			roomRecap = null;
		}
	}

	async function closePersonalRecap() {
		category = -1;

		if (user == null) return;

		if (viewUser == null) {
			const success = await PostViewedUserRecap(user!.id, year);

			if (success)
				feedbackDialog.set({
					title: 'Recap Viewed',
					content:
						'You have received the "Recap 2026" badge for viewing your personal Recap. Check it out in your cosmetics!',
					visible: true
				});
		}
	}
</script>

<svelte:head>
	<title>Recap {year} | TurtegBot</title>
</svelte:head>

<section class="recap">
	<section class="wall-of-text welcome">
		<canvas class="fireworks-canvas" bind:this={fireworksCanvas} aria-hidden="true"></canvas>
		<div class="welcome-content">
			{#if user && !viewUser}
				<h2>Welcome back, <span style="color:{user?.role.color}">{user?.display_name}</span></h2>
			{:else if viewUser}
				<h2 style="color: #b5b5b5">
					Viewing Recap for
					<span style="color:{viewUser?.role.color}">{viewUser?.display_name}</span>
				</h2>
			{/if}
			<h1>TurtegBot Recap {year}</h1>
			<p>Let's dive into your year with TurtegBot</p>
		</div>
	</section>

	<UserSearch
		onSelect={(u) => {
			getRecapsBySearch(u);
		}}
		selectionMode
	/>

	<section class="categories">
		<Button
			onclick={() => (category = 0)}
			style="background-color: {category === 0 ? 'red' : ''}"
			disabled={!roomRecap}>Channel</Button
		>
		<Button
			onclick={() => (category = 1)}
			style="background-color: {category === 1 ? 'red' : ''}"
			disabled={!userRecap}>User</Button
		>
		<Button
			onclick={() => (category = 2)}
			style="background-color: {category === 2 ? 'red' : ''}"
			disabled={!communityRecap}>Community</Button
		>
	</section>

	{#if isLoading}
		<LoadingIndicator />
	{:else if category === -1}
		{#if (userRecap || roomRecap) && user}
			<section class="wall-of-text">
				<h1>Select a Recap Category</h1>
				<h2>Please choose a category above to view your {year} Recap.</h2>
			</section>
		{/if}

		{#if !userRecap && !roomRecap && user}
			<section class="wall-of-text">
				<h1>No Recap Available</h1>
				<h2>It seems like you don't have any Recap data for {year}.</h2>
				<p>
					You had to use TurtegBot in {year} at least once in order to have a Recap. But don't worry,
					keep using the bot and you'll get one next year!
				</p>
				<p>For now, feel free to explore the community Recap.</p>
			</section>
		{/if}

		{#if !user}
			<section class="wall-of-text">
				<h1>Please Log In</h1>
				<h2>You need to be logged in to view your personal Recaps.</h2>
			</section>
		{/if}
	{:else if category === 0 && roomRecap}
		<section class="recap-view theme-{activeTheme}">
			<div class="ambient-glow" aria-hidden="true"></div>
			<div class="ambient-grid" aria-hidden="true"></div>

			<div class="recap-stage">
				<RoomRecapSlideshow
					{roomRecap}
					roomName={roomRecap.room_name || activeUser?.display_name}
					{year}
					onClose={() => (category = -1)}
					bind:activeTheme
				/>
				<p class="generated-stamp">Generated: {roomRecap?.generated_at}</p>
			</div>
		</section>
	{:else if category === 1 && userRecap && activeUser}
		<section class="recap-view theme-{activeTheme}">
			<div class="ambient-glow" aria-hidden="true"></div>
			<div class="ambient-grid" aria-hidden="true"></div>

			<div class="recap-stage">
				<UserRecapSlideshow
					{userRecap}
					user={activeUser}
					{year}
					onClose={closePersonalRecap}
					bind:activeTheme
				/>
				<p class="generated-stamp">Generated: {userRecap?.generated_at}</p>
			</div>
		</section>
	{:else if category === 2 && communityRecap}
		<section class="recap-view theme-{activeTheme}">
			<div class="ambient-glow" aria-hidden="true"></div>
			<div class="ambient-grid" aria-hidden="true"></div>

			<div class="recap-stage">
				<CommunityRecapSlideshow
					{communityRecap}
					{year}
					onClose={() => (category = -1)}
					bind:activeTheme
				/>
				<p class="generated-stamp">Generated: {communityRecap?.generated_at}</p>
			</div>
		</section>
	{/if}
</section>

<style lang="scss">
	.recap {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		text-align: center;
		gap: 0.5rem;
		font-size: 1.25rem;

		h1 {
			margin: 0;
		}

		section {
			width: 100%;
		}

		.welcome {
			position: relative;
			width: 100%;
			height: 220px;
			background: #070913;
			overflow: hidden;
			display: flex;
			justify-content: center;
			align-items: center;
			flex-direction: column;
			clip-path: polygon(0 100%, 100% 85%, 100% 0, 0 0);

			.fireworks-canvas {
				position: absolute;
				inset: 0;
				width: 100%;
				height: 100%;
				pointer-events: none;
				z-index: 0;
			}

			.welcome-content {
				position: relative;
				z-index: 1;
				display: flex;
				flex-direction: column;
				align-items: center;
				text-shadow: 0 2px 14px rgba(0, 0, 0, 0.85);
			}
		}

		.wall-of-text {
			h1 {
				font-size: 2.5rem;
				margin-bottom: 0.5rem;
			}
			h2,
			p {
				margin: 0;
			}
		}
	}

	.fake-background {
		position: fixed;
		top: 0;
		left: 0;
		width: 100%;
		height: 100%;
		background-color: #000000;
		background-size: cover;
		z-index: -1;
		filter: blur(8px);
	}

	.recap-view {
		position: fixed;
		inset: 0;
		height: 100dvh;
		z-index: 1000;
		background: #06080f;
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		overflow: hidden;
		--glow-primary: rgba(126, 34, 206, 0.38);
		--glow-secondary: rgba(49, 46, 129, 0.28);

		&.theme-purple {
			--glow-primary: rgba(126, 34, 206, 0.38);
			--glow-secondary: rgba(49, 46, 129, 0.28);
		}
		&.theme-cyber {
			--glow-primary: rgba(13, 148, 136, 0.36);
			--glow-secondary: rgba(29, 78, 216, 0.28);
		}
		&.theme-indigo {
			--glow-primary: rgba(79, 70, 229, 0.38);
			--glow-secondary: rgba(107, 33, 168, 0.28);
		}
		&.theme-amber {
			--glow-primary: rgba(217, 119, 6, 0.35);
			--glow-secondary: rgba(154, 52, 18, 0.26);
		}
		&.theme-emerald {
			--glow-primary: rgba(5, 150, 105, 0.36);
			--glow-secondary: rgba(6, 78, 59, 0.28);
		}
		&.theme-crimson {
			--glow-primary: rgba(225, 29, 72, 0.36);
			--glow-secondary: rgba(136, 19, 55, 0.26);
		}
	}

	.ambient-glow {
		position: absolute;
		width: 780px;
		height: 780px;
		border-radius: 50%;
		background: radial-gradient(
			circle,
			var(--glow-primary) 0%,
			var(--glow-secondary) 45%,
			transparent 72%
		);
		filter: blur(70px);
		pointer-events: none;
		transition: background 0.7s ease;
		animation: ambientFloat 10s ease-in-out infinite alternate;
	}

	.ambient-grid {
		position: absolute;
		inset: 0;
		background-image: radial-gradient(rgba(255, 255, 255, 0.06) 1px, transparent 1px);
		background-size: 28px 28px;
		mask-image: radial-gradient(circle at center, black 35%, transparent 80%);
		pointer-events: none;
	}

	.recap-stage {
		position: relative;
		z-index: 2;
		width: 100%;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 12px;
		padding: 16px;

		@media (max-width: 640px) {
			height: 100%;
			padding: 0;
			gap: 0;
		}
	}

	.generated-stamp {
		margin: 0;
		font-size: 0.78rem;
		color: rgba(255, 255, 255, 0.45);
		letter-spacing: 0.02em;

		@media (max-width: 640px) {
			position: absolute;
			bottom: max(8px, env(safe-area-inset-bottom));
			left: 50%;
			transform: translateX(-50%);
			z-index: 25;
			font-size: 0.68rem;
			pointer-events: none;
		}
	}

	@keyframes ambientFloat {
		0% {
			transform: translate(-24px, -18px) scale(0.96);
		}
		100% {
			transform: translate(24px, 18px) scale(1.06);
		}
	}
</style>
