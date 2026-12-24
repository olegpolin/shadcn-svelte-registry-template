<script lang="ts">
  import * as Card from '#lib/components/ui/card/index.js';
  import * as Item from '#lib/components/ui/item/index.js';
  import { Progress } from '#lib/components/ui/progress/index.js';

  const targets = [
    { name: 'Retirement', target: '$420,000', saved: '$273,000', progress: 65 },
    { name: 'Real Estate', target: '$85,000', saved: '$27,200', progress: 32 },
  ];
</script>

<Card.Root>
  <Card.Header>
    <Card.Title>Savings Targets</Card.Title>
    <Card.Description>
      Active milestones for 2024 across your portfolio. Monitor how close you are to each savings
      goal.
    </Card.Description>
  </Card.Header>
  <Card.Content>
    <Item.Group class="gap-3">
      {#each targets as { name, target, saved, progress } (name)}
        <Item.Root role="listitem" variant="muted" class="flex-col flex-nowrap items-stretch">
          <Item.Content class="gap-3">
            <Item.Description class="text-xs leading-normal font-medium tracking-wider uppercase">
              {name}
            </Item.Description>
            <span class="text-3xl font-semibold tabular-nums">{target}</span>
            <Progress value={progress} aria-label="{name} savings progress" />
          </Item.Content>
          <Item.Footer>
            <span class="text-sm text-muted-foreground">{progress}% achieved</span>
            <span class="text-sm font-medium tabular-nums">{saved}</span>
          </Item.Footer>
        </Item.Root>
      {/each}
    </Item.Group>
  </Card.Content>
  <Card.Footer>
    <Card.Description>You have not met your targets for this year.</Card.Description>
  </Card.Footer>
</Card.Root>
