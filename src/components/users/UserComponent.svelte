<script lang="ts">
	import { GetUserPage } from '$lib/API/Users';
	import loadingImageTexture from '$lib/assets/loading_texture.webp';

	let {
		userId,
		username,
		profileImageUrl,
		loadUserData = false,
		delayMs = 0
	}: {
		userId?: number | null;
		username?: string | null;
		profileImageUrl?: string | null;
		loadUserData?: boolean;
		delayMs: number;
	} = $props();

	let fetchedUsername = $state<string | null>(null);
	let fetchedAvatar = $state<string | null>(null);

	$effect(() => {
		const id = userId;
		const d = delayMs;
		if ((username && profileImageUrl) || !loadUserData) return;
		if (!id) {
			fetchedUsername = null;
			fetchedAvatar = null;
			return;
		}

		let cancelled = false;
		let timeoutId: ReturnType<typeof setTimeout> | undefined;

		const fetchData = async () => {
			if (d > 0) {
				await new Promise((resolve) => {
					timeoutId = setTimeout(resolve, d);
				});
			}
			if (!cancelled) {
				await getUserData(id);
			}
		};

		fetchData();

		return () => {
			cancelled = true;
			if (timeoutId) clearTimeout(timeoutId);
		};
	});

	const getUserData = async (id: number) => {
		if (!id) return;
		const userPage = await GetUserPage(id.toString());
		if (userPage?.user) {
			fetchedUsername = userPage.user.display_name;
			fetchedAvatar = userPage.user.profile_image_url;
		}
	};

	let displayUsername = $derived(username || fetchedUsername || '...');
	let displayAvatar = $derived(profileImageUrl || fetchedAvatar || loadingImageTexture);
</script>

<span class="user">
	<a href="/users/{userId}">
		{#if displayAvatar !== loadingImageTexture || loadUserData}
			<img src={displayAvatar} alt="User Avatar" />
		{/if}
		{displayUsername}
	</a>
</span>

<style lang="scss">
	span.user {
		margin: 0;
		a {
			display: flex;
			align-items: center;
			justify-content: center;
			gap: 5px;

			img {
				width: 1.5rem;
				border-radius: 50%;
			}

			text-decoration: none;
			color: inherit;
		}
	}
</style>
