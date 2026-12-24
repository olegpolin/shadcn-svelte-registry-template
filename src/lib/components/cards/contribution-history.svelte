<script lang="ts">
  import { Button } from '#lib/components/ui/button/index.js';
  import * as Card from '#lib/components/ui/card/index.js';
  import * as Item from '#lib/components/ui/item/index.js';

  const chartData = [
    { month: 'Dec', amount: 800 },
    { month: 'Jan', amount: 1100 },
    { month: 'Feb', amount: 900 },
    { month: 'Mar', amount: 1300 },
    { month: 'Apr', amount: 750 },
  ];
  const maxAmount = Math.max(...chartData.map((item) => item.amount));
</script>

<Card.Root>
  <Card.Header>
    <Card.Title>Contribution History</Card.Title>
    <Card.Description>Last 5 months of activity</Card.Description>
  </Card.Header>
  <Card.Content>
    <div
      class="flex h-50 items-end gap-3"
      role="img"
      aria-label="Last 5 months of contribution activity"
    >
      {#each chartData as { month, amount }, index (month)}
        <div class="flex h-full flex-1 flex-col justify-end gap-2">
          <div
            class="rounded-sm"
            style:height="{(amount / maxAmount) * 100}%"
            style:background="var(--chart-{index + 1})"
          ></div>
          <span class="text-center text-xs text-muted-foreground">
            {month}
          </span>
        </div>
      {/each}
    </div>
  </Card.Content>
  <Card.Content>
    <div class="grid gap-3 xl:grid-cols-2">
      <Item.Root variant="muted" class="flex-col items-stretch">
        <Item.Content class="gap-1">
          <Item.Description class="text-xs leading-normal font-medium tracking-wider uppercase">
            Upcoming
          </Item.Description>
          <span class="text-base font-semibold">May 2024</span>
          <span class="text-sm text-muted-foreground">Scheduled</span>
        </Item.Content>
      </Item.Root>
      <Item.Root variant="muted" class="hidden flex-col items-stretch xl:flex">
        <Item.Content class="gap-1">
          <Item.Description class="text-xs leading-normal font-medium tracking-wider uppercase">
            Savings Plan
          </Item.Description>
          <span class="text-base font-semibold">Accelerated</span>
          <span class="text-sm text-muted-foreground">Recurring</span>
        </Item.Content>
      </Item.Root>
    </div>
  </Card.Content>
  <Card.Footer>
    <Button class="w-full">View Full Report</Button>
  </Card.Footer>
</Card.Root>
