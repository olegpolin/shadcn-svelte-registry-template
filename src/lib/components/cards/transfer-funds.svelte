<script lang="ts">
  import XIcon from '@lucide/svelte/icons/x';
  import { Button } from '#lib/components/ui/button/index.js';
  import * as Card from '#lib/components/ui/card/index.js';
  import * as Field from '#lib/components/ui/field/index.js';
  import * as InputGroup from '#lib/components/ui/input-group/index.js';
  import * as Item from '#lib/components/ui/item/index.js';
  import * as Select from '#lib/components/ui/select/index.js';
  import { Separator } from '#lib/components/ui/separator/index.js';

  const accounts = [
    { label: 'Main Checking (··8402)', value: 'checking' },
    { label: 'Business (··7731)', value: 'business' },
    { label: 'High Yield Savings (··1192)', value: 'savings' },
    { label: 'Investment (··3349)', value: 'investment' },
  ];
</script>

{#snippet account(id: string, label: string, value: string)}
  <Field.Field>
    <Field.Label for={id}>{label}</Field.Label>
    <Select.Root type="single" items={accounts} {value}>
      <Select.Trigger {id} class="w-full">
        <Select.Value />
      </Select.Trigger>
      <Select.Content class="w-(--bits-select-anchor-width)">
        <Select.Group>
          {#each accounts as item (item.value)}
            <Select.Item value={item.value}>{item.label}</Select.Item>
          {/each}
        </Select.Group>
      </Select.Content>
    </Select.Root>
  </Field.Field>
{/snippet}

<Card.Root>
  <Card.Header>
    <Card.Title>Transfer Funds</Card.Title>
    <Card.Description>Move money between your connected accounts.</Card.Description>
    <Card.Action>
      <Button variant="ghost" size="icon-sm" class="bg-muted" aria-label="Dismiss transfer funds">
        <XIcon />
      </Button>
    </Card.Action>
  </Card.Header>
  <Card.Content>
    <Field.Group>
      <Field.Field>
        <Field.Label for="transfer-amount">Amount to Transfer</Field.Label>
        <InputGroup.Root>
          <InputGroup.Addon>
            <InputGroup.Text>$</InputGroup.Text>
          </InputGroup.Addon>
          <InputGroup.Input id="transfer-amount" value="1,200.00" />
        </InputGroup.Root>
      </Field.Field>
      {@render account('from-account', 'From Account', 'checking')}
      {@render account('to-account', 'To Account', 'savings')}
      <Item.Root variant="muted" class="flex-col items-stretch">
        <Item.Content class="gap-3">
          <div class="flex items-center justify-between">
            <span class="text-sm text-muted-foreground">Estimated arrival</span>
            <span class="text-sm font-medium">Today, Apr 14</span>
          </div>
          <Separator />
          <div class="flex items-center justify-between">
            <span class="text-sm text-muted-foreground">Transaction fee</span>
            <span class="text-sm font-medium tabular-nums">$0.00</span>
          </div>
          <Separator />
          <div class="flex items-center justify-between">
            <span class="text-sm font-medium">Total amount</span>
            <span class="text-sm font-semibold tabular-nums">$1,200.00</span>
          </div>
        </Item.Content>
      </Item.Root>
    </Field.Group>
  </Card.Content>
  <Card.Footer>
    <Button class="w-full">Confirm Transfer</Button>
  </Card.Footer>
</Card.Root>
