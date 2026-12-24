<script lang="ts">
  import XIcon from '@lucide/svelte/icons/x';
  import { Button } from '#lib/components/ui/button/index.js';
  import * as Card from '#lib/components/ui/card/index.js';
  import * as Item from '#lib/components/ui/item/index.js';

  // The bars are percentages of the best quarter.
  const holdings = [
    { name: 'Vanguard', shares: '450 Shares', bars: [58, 64, 60, 100] },
    { name: 'S&P 500 VOO', shares: '112 Shares', bars: [56, 66, 100, 68] },
    { name: 'Apple AAPL', shares: '85 Shares', bars: [50, 58, 100, 75] },
    { name: 'Realty Income', shares: '320 Shares', bars: [67, 72, 78, 100] },
  ];
</script>

<Card.Root>
  <Card.Header>
    <Card.Title>Q2 Dividend Income</Card.Title>
    <Card.Description>Quarterly dividend payouts across your portfolio holdings.</Card.Description>
    <Card.Action>
      <Button variant="ghost" size="icon-sm" class="bg-muted" aria-label="Dismiss dividend income">
        <XIcon />
      </Button>
    </Card.Action>
  </Card.Header>
  <Card.Content>
    <Item.Group>
      {#each holdings as { name, shares, bars } (name)}
        <Item.Root role="listitem" variant="muted">
          <Item.Content>
            <Item.Title>{name}</Item.Title>
            <Item.Description>{shares}</Item.Description>
          </Item.Content>
          <div
            class="flex h-8 w-24 items-end gap-1"
            role="img"
            aria-label="{name} quarterly dividends"
          >
            {#each bars as height, index (index)}
              <div class="flex-1 rounded-t bg-chart-2" style:height="{height}%"></div>
            {/each}
          </div>
        </Item.Root>
      {/each}
    </Item.Group>
  </Card.Content>
</Card.Root>
