<script lang="ts">
  import AccountAccess from './account-access.svelte';
  import Analytics from './analytics.svelte';
  import ClaimableBalance from './claimable-balance.svelte';
  import ContributionHistory from './contribution-history.svelte';
  import DistributeTrack from './distribute-track.svelte';
  import DividendIncome from './dividend-income.svelte';
  import NavMenus from './nav-menus.svelte';
  import NewMilestone from './new-milestone.svelte';
  import Notifications from './notifications.svelte';
  import Payments from './payments.svelte';
  import PayoutThreshold from './payout-threshold.svelte';
  import PowerUsage from './power-usage.svelte';
  import QrConnect from './qr-connect.svelte';
  import SavingsTargets from './savings-targets.svelte';
  import Skeletons from './skeletons.svelte';
  import TransferFunds from './transfer-funds.svelte';
  import UiElements from './ui-elements.svelte';
</script>

<div
  class="relative overflow-hidden bg-linear-to-b from-background to-muted to-[240px] p-4 pb-0 [--gap:--spacing(6)] md:[--gap:--spacing(8)] lg:[--gap:--spacing(6)] [--radius:1.1rem] md:p-12 md:pb-0 lg:p-6 lg:pb-0 min-[118.75rem]:[--gap:--spacing(10)] dark:to-background **:data-[slot=card]:[--card-spacing:--spacing(5)] **:data-[slot=card-header]:gap-1.5 **:data-[slot=field-content]:gap-1 **:data-[slot=field-group]:gap-6 **:data-[slot=field-label]:leading-none **:data-[slot=field]:gap-3 **:data-[slot=item]:gap-3.5 **:data-[slot=item]:px-4 **:data-[slot=item]:py-3.5 **:data-[slot=progress]:h-2"
>
  <div class="relative mx-auto max-w-3xl lg:max-w-475">
    <Skeletons class="right-full mr-10" />
    <Skeletons class="left-full ml-10" />
    <div
      class="grid gap-(--gap) *:flex *:flex-col *:gap-(--gap) md:grid-cols-2 lg:grid-cols-3 min-[87.5rem]:grid-cols-4 min-[118.75rem]:grid-cols-5"
    >
      <div>
        <UiElements />
        <NavMenus />
        <SavingsTargets />
      </div>
      <div class="max-lg:hidden">
        <ContributionHistory />
        <ClaimableBalance />
        <DividendIncome />
      </div>
      <div class="max-[87.5rem]:hidden">
        <NewMilestone />
        <PayoutThreshold />
        <AccountAccess />
      </div>
      <div class="max-md:hidden">
        <QrConnect />
        <TransferFunds />
        <Payments />
      </div>
      <div class="max-[118.75rem]:hidden">
        <DistributeTrack />
        <Analytics />
        <Notifications />
        <PowerUsage />
      </div>
    </div>
  </div>
  <div
    class="pointer-events-none absolute inset-x-0 bottom-0 h-48 bg-linear-to-t from-background via-muted/80 to-transparent lg:h-80 xl:h-64 dark:via-background/80"
  ></div>
</div>
