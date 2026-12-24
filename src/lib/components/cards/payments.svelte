<script lang="ts">
  import ArrowRightIcon from '@lucide/svelte/icons/arrow-right';
  import CalendarIcon from '@lucide/svelte/icons/calendar';
  import ChevronRightIcon from '@lucide/svelte/icons/chevron-right';
  import EllipsisIcon from '@lucide/svelte/icons/ellipsis';
  import RefreshCwIcon from '@lucide/svelte/icons/refresh-cw';
  import SettingsIcon from '@lucide/svelte/icons/settings';
  import { Button } from '#lib/components/ui/button/index.js';
  import * as Card from '#lib/components/ui/card/index.js';
  import * as Item from '#lib/components/ui/item/index.js';

  const items = [
    {
      icon: SettingsIcon,
      title: 'Change transfer limit',
      description: 'Adjust how much you can send from your balance.',
    },
    {
      icon: CalendarIcon,
      title: 'Scheduled transfers',
      description: 'Set up a transfer to send at a later date.',
    },
    {
      icon: RefreshCwIcon,
      title: 'Recurring card payments',
      description: 'Manage your repeated card transactions.',
    },
  ];
</script>

<Card.Root>
  <Card.Header>
    <nav aria-label="Breadcrumb" class="flex items-center gap-2.5 text-muted-foreground">
      <a href="/" class="hover:text-foreground">Home</a>
      <ChevronRightIcon class="size-3.5" />
      <Button variant="ghost" size="icon-sm" class="justify-start" aria-label="Account options">
        <EllipsisIcon />
      </Button>
      <ChevronRightIcon class="size-3.5" />
      <span class="text-foreground">Payments</span>
    </nav>
  </Card.Header>
  <Card.Content>
    <Item.Group>
      {#each items as { icon: Icon, title, description } (title)}
        <Item.Root role="listitem" variant="muted">
          <Item.Media variant="icon">
            <Icon />
          </Item.Media>
          <Item.Content>
            <Item.Title>{title}</Item.Title>
            <Item.Description>{description}</Item.Description>
          </Item.Content>
          <ArrowRightIcon class="size-4 text-muted-foreground" />
        </Item.Root>
      {/each}
    </Item.Group>
  </Card.Content>
</Card.Root>
