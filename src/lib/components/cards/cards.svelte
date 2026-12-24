<script lang="ts">
	import AccountAccess from './account-access.svelte';
	import ClaimableBalance from './claimable-balance.svelte';
	import ContributionHistory from './contribution-history.svelte';
	import NavMenus from './nav-menus.svelte';
	import NewMilestone from './new-milestone.svelte';
	import PayoutThreshold from './payout-threshold.svelte';
	import QrConnect from './qr-connect.svelte';
	import UiElements from './ui-elements.svelte';
</script>

<div
	class="relative bg-linear-to-b from-background to-muted to-[240px] p-4 md:p-12 lg:p-6 dark:to-background [--radius:1.1rem] **:data-[slot=card]:[--card-spacing:--spacing(5)]"
>
	<div
		class="mx-auto grid max-w-400 gap-6 md:gap-8 lg:gap-6 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4"
	>
		<div class="flex flex-col gap-6">
			<UiElements />
			<NavMenus />
		</div>
		<div class="hidden flex-col gap-6 lg:flex">
			<ContributionHistory />
			<ClaimableBalance />
		</div>
		<div class="hidden flex-col gap-6 xl:flex">
			<NewMilestone />
			<PayoutThreshold />
		</div>
		<div class="hidden flex-col gap-6 md:flex">
			<QrConnect />
			<AccountAccess />
		</div>
	</div>
	<div
		class="pointer-events-none absolute inset-x-0 bottom-0 h-48 bg-linear-to-t from-background to-transparent"
	></div>
</div>
