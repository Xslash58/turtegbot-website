<script lang="ts">
	import { onMount } from 'svelte';
	import SideBar from '$components/admin/SideBar.svelte';

	let { children } = $props();

	onMount(async () => {
		console.log('Admin layout mounted');
	});
</script>

<svelte:head>
	<title>Admin | TurtegBot</title>
</svelte:head>

<section class="user-layout">
	<SideBar />
	<section class="user-content">
		{@render children?.()}
	</section>
</section>

<style lang="scss">
	.user-layout {
		display: flex;
		flex-direction: row;
		flex: 1;
	}

	.user-content {
		flex: 1;
		display: flex;
		flex-direction: column;
		min-height: 0;
		padding: 20px;
	}

	@media (max-width: 768px) {
		.user-layout {
			flex-direction: column;
			flex: 1;
		}
	}
</style>
