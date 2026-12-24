<script lang="ts">
  import { Badge } from '#lib/components/ui/badge/index.js';
  import * as Card from '#lib/components/ui/card/index.js';
  import * as Item from '#lib/components/ui/item/index.js';
  import { Separator } from '#lib/components/ui/separator/index.js';

  const netRoyalties = 1248.75;
  const processingFee = 37.46;
  const totalClaimable = netRoyalties - processingFee;

  const formatCurrency = (amount: number) =>
    amount.toLocaleString('en-US', {
      minimumFractionDigits: 2,
      maximumFractionDigits: 2,
    });
</script>

<Card.Root>
  <Card.Header>
    <Card.Description>Claimable Balance</Card.Description>
    <Card.Title class="text-4xl leading-snug tabular-nums">
      {formatCurrency(totalClaimable)}
    </Card.Title>
    <Badge variant="outline">
      <span class="size-2 rounded-full bg-yellow-500"></span>
      Pending Setup
    </Badge>
  </Card.Header>
  <Card.Content class="flex flex-1 flex-col justify-end">
    <Item.Root variant="muted" class="flex-col items-stretch">
      <Item.Content class="gap-3">
        <div class="flex items-center justify-between">
          <span class="text-sm text-muted-foreground">Net Royalties</span>
          <span class="text-sm font-medium tabular-nums">
            {formatCurrency(netRoyalties)}
          </span>
        </div>
        <div class="flex items-center justify-between">
          <span class="text-sm text-muted-foreground">Processing Fee</span>
          <span class="text-sm font-medium tabular-nums">
            -{formatCurrency(processingFee)}
          </span>
        </div>
        <Separator />
        <div class="flex items-center justify-between">
          <span class="text-sm text-muted-foreground">Total Ready to Claim</span>
          <span class="text-sm font-semibold tabular-nums">
            {formatCurrency(totalClaimable)} USD
          </span>
        </div>
      </Item.Content>
    </Item.Root>
  </Card.Content>
  <Card.Footer>
    <Card.Description>
      Once your bank is connected, balances over $10.00 are automatically eligible for monthly
      distribution on the 15th of each month.
    </Card.Description>
  </Card.Footer>
</Card.Root>
