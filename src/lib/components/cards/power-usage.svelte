<script lang="ts">
  import * as Card from '#lib/components/ui/card/index.js';
  import { Separator } from '#lib/components/ui/separator/index.js';

  // The usage is a percentage of the highest hour.
  const chartData = [
    { hour: '6a', usage: 32 },
    { hour: '8a', usage: 74 },
    { hour: '10a', usage: 82 },
    { hour: '12p', usage: 63 },
    { hour: '2p', usage: 89 },
    { hour: '4p', usage: 76 },
    { hour: '6p', usage: 100 },
    { hour: '8p', usage: 84 },
  ];
</script>

<Card.Root>
  <Card.Header>
    <Card.Title>Power Usage</Card.Title>
    <Card.Description>Whole Home</Card.Description>
  </Card.Header>
  <Card.Content class="flex flex-col gap-4">
    <div class="flex h-35 items-end gap-2" role="img" aria-label="Power usage by hour">
      {#each chartData as { hour, usage } (hour)}
        <div class="flex h-full flex-1 flex-col justify-end gap-1.5">
          <div class="rounded-t bg-chart-2" style:height="{usage}%"></div>
          <span class="text-center text-xs text-muted-foreground">{hour}</span>
        </div>
      {/each}
    </div>
    <Separator />
    <div class="grid grid-cols-2 gap-4">
      <div class="flex flex-col gap-0.5">
        <span class="text-sm text-muted-foreground">Currently Using</span>
        <span class="text-lg font-semibold tabular-nums">3.4 kW</span>
      </div>
      <div class="flex flex-col gap-0.5">
        <span class="text-sm text-muted-foreground">Solar Gen</span>
        <span class="text-lg font-semibold tabular-nums">+1.2 kW</span>
      </div>
    </div>
  </Card.Content>
</Card.Root>
