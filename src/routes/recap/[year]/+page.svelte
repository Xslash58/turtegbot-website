<script lang="ts">
	import type { Recap, RoomRecap } from '$lib/API/Models/Recap';
	import type { SearchUser, User } from '$lib/API/Models/Users';
	import { GetRoomRecap, GetUserRecap, PostViewedUserRecap } from '$lib/API/Recap';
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
	import type { StorySlide } from '$components/Recap/RecapStoryShell.svelte';
	// import RecapShareCard from '$components/Recap/RecapShareCard.svelte';

	let user: User | null = $state(null);
	let viewUser: User | null = $state(null);
	let userRecap: Recap | null = $state(null);
	let roomRecap: RoomRecap | null = $state(null);

	let activeTheme = $state<StorySlide['theme']>('purple');
	let activeUser = $derived(viewUser ?? user);

	let year = $state(page.params.year ?? new Date().getFullYear().toString());
	let isLoading = $state(true);
	let category = $state(-1);

	myUser.subscribe((value) => {
		if (value) user = value;
		if (value && window) {
			getRecaps(value);
		}
	});

	onMount(() => {
		console.log('Recap page mounted');

		if (!import.meta.env.VITE_RECAPS || import.meta.env.VITE_RECAPS == '0') {
			goto('/');
			return;
		}

		isLoading = false;
	});

	function getRecaps(targetUser: User) {
		GetUserRecap(targetUser.id, year).then((recap) => {
			userRecap = recap;
			console.log('User Recap:', userRecap);
			isLoading = false;
		});
		if (
			Object.keys(targetUser.roomIds).length > 0 &&
			Object.keys(targetUser.roomIds).includes('TWITCH')
		) {
			const roomId = targetUser.roomIds['TWITCH'];
			GetRoomRecap(roomId, year).then((recap) => {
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
			confirmationDialog.set({
				text: 'The selected user did not login to this website yet, so no Recap is available.',
				visible: true
			});
			userRecap = null;
			roomRecap = null;
		}
	}

	async function closePersonalRecap() {
		console.log('Closing personal recap');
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
	<section class="fake-background"></section>

	<section class="wall-of-text welcome">
		{#if user && !viewUser}
			<h2>Welcome back, <span style="color:{user?.role.color}">{user?.display_name}</span></h2>
		{:else if viewUser}
			<h2 style="color: #6b6b6b">
				Viewing Recap for <span style="color:{viewUser?.role.color}">{viewUser?.display_name}</span>
			</h2>
		{/if}
		<h1>TurtegBot Recap {year}</h1>
		<p>Let's dive into your year with TurtegBot</p>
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
		<Button onclick={() => (category = 2)} style="background-color: {category === 2 ? 'red' : ''}"
			>Community</Button
		>
	</section>

	{#if isLoading}
		<LoadingIndicator />
	{:else if !userRecap && category === 1}
		<section class="wall-of-text">
			<h1>No Recap Available</h1>
			<h2>It seems like you don't have any Recap data for {year}.</h2>
			<p>
				You had to use TurtegBot in {year} in order to have a Recap. But don't worry, keep using the
				bot and you'll get one next year!
			</p>
		</section>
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
			<!-- <RecapShareCard user={user!} userRecap={userRecap!} {year} /> -->
			<p class="generated-stamp">Generated: {roomRecap?.generated_at}</p>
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
	{:else if category === 2}
		<!-- <RecapShareCard user={user!} userRecap={userRecap!} {year} /> -->
		<p class="generated-stamp">Generated: ±{year}-12-29T21:50:00</p>
	{/if}
</section>

<style lang="scss">
	.recap {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		text-align: center;
		font-size: 1.25rem;

		h1 {
			margin: 0;
		}

		section {
			width: 100%;
		}

		.welcome {
			width: 100%;
			height: 200px;
			background: linear-gradient(90deg, #00b8ff 0%, #5ceeff 50%, #00b8ff 100%);
			background-size: 500% 100%;
			animation: rainbow-slide 12s linear infinite;
			display: flex;
			justify-content: center;
			align-items: center;
			flex-direction: column;
			clip-path: polygon(0 100%, 100% 85%, 100% 0, 0 0);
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

	@keyframes rainbow-slide {
		0% {
			background-position: 0% 50%;
		}
		100% {
			background-position: 125% 50%;
		}
	}
</style>
