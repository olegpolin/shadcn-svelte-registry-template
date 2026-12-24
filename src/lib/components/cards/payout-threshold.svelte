<script lang="ts">
  import XIcon from '@lucide/svelte/icons/x';
  import { Button } from '#lib/components/ui/button/index.js';
  import * as Card from '#lib/components/ui/card/index.js';
  import * as Field from '#lib/components/ui/field/index.js';
  import { Progress } from '#lib/components/ui/progress/index.js';
  import * as Select from '#lib/components/ui/select/index.js';
  import { Textarea } from '#lib/components/ui/textarea/index.js';

  const CURRENCIES = [
    { label: 'USD — United States Dollar', value: 'usd' },
    { label: 'EUR — Euro', value: 'eur' },
    { label: 'GBP — British Pound', value: 'gbp' },
    { label: 'JPY — Japanese Yen', value: 'jpy' },
  ];
</script>

<Card.Root>
  <Card.Header>
    <Card.Title>Payout Threshold</Card.Title>
    <Card.Description>
      Set the minimum balance required before a payout is triggered.
    </Card.Description>
    <Card.Action>
      <Button variant="ghost" size="icon-sm" class="bg-muted" aria-label="Dismiss payout threshold">
        <XIcon />
      </Button>
    </Card.Action>
  </Card.Header>
  <Card.Content>
    <Field.Group>
      <Field.Field>
        <Field.Label for="preferred-currency">Preferred Currency</Field.Label>
        <Select.Root type="single" items={CURRENCIES} value="usd">
          <Select.Trigger id="preferred-currency" class="w-full">
            <Select.Value />
          </Select.Trigger>
          <Select.Content class="w-(--bits-select-anchor-width)">
            <Select.Group>
              {#each CURRENCIES as item (item.value)}
                <Select.Item value={item.value}>
                  {item.label}
                </Select.Item>
              {/each}
            </Select.Group>
          </Select.Content>
        </Select.Root>
      </Field.Field>
      <Field.Field>
        <div class="flex items-baseline justify-between">
          <Field.Label id="min-payout-label">Minimum Payout Amount</Field.Label>
          <span class="text-2xl font-semibold tabular-nums">$2500.00</span>
        </div>
        <Progress
          value={25}
          aria-labelledby="min-payout-label"
          aria-valuetext="$2,500 of $10,000"
        />
        <div class="flex items-center justify-between">
          <Field.Description>$50 (MIN)</Field.Description>
          <Field.Description>$10,000 (MAX)</Field.Description>
        </div>
      </Field.Field>
      <Field.Field>
        <Field.Label for="payout-notes">Notes</Field.Label>
        <Textarea
          id="payout-notes"
          placeholder="Add any notes for this payout configuration..."
          class="min-h-25"
        />
      </Field.Field>
    </Field.Group>
  </Card.Content>
  <Card.Footer>
    <Button class="w-full">Save Threshold</Button>
  </Card.Footer>
</Card.Root>
