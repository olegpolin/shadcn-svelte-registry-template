---
title: Item
description: A versatile component for displaying content with media, title, description, and actions.
---

<script>
  import InstallCommand from '#lib/components/install-command.svelte';
</script>

```svelte run
<script lang="ts">
  import BadgeCheckIcon from '@lucide/svelte/icons/badge-check';
  import ChevronRightIcon from '@lucide/svelte/icons/chevron-right';
  import * as Item from '#lib/components/ui/item/index.js';
  import { Button } from '#lib/components/ui/button/index.js';
</script>

<div class="flex w-full max-w-md flex-col gap-6">
  <Item.Root variant="outline">
    <Item.Content>
      <Item.Title>Basic Item</Item.Title>
      <Item.Description>A simple item with title and description.</Item.Description>
    </Item.Content>
    <Item.Actions>
      <Button variant="outline" size="sm">Action</Button>
    </Item.Actions>
  </Item.Root>
  <Item.Root variant="outline" size="sm">
    {#snippet child({ props })}
      <a href="/" {...props}>
        <Item.Media>
          <BadgeCheckIcon class="size-5" />
        </Item.Media>
        <Item.Content>
          <Item.Title>Your profile has been verified.</Item.Title>
        </Item.Content>
        <Item.Actions>
          <ChevronRightIcon class="size-4" />
        </Item.Actions>
      </a>
    {/snippet}
  </Item.Root>
</div>
```

## Installation

<InstallCommand name="item" />

## Usage

```svelte
<script lang="ts">
  import * as Item from '#lib/components/ui/item/index.js';
</script>

<Item.Root>
  <Item.Header>Item Header</Item.Header>
  <Item.Media />
  <Item.Content>
    <Item.Title>Item</Item.Title>
    <Item.Description>Item</Item.Description>
  </Item.Content>
  <Item.Actions />
  <Item.Footer>Item Footer</Item.Footer>
</Item.Root>
```

## Variant

Use the `variant` prop to change the visual style of the item.

```svelte run
<script lang="ts">
  import InboxIcon from '@lucide/svelte/icons/inbox';
  import * as Item from '#lib/components/ui/item/index.js';
</script>

<div class="flex w-full max-w-md flex-col gap-6">
  <Item.Root>
    <Item.Media variant="icon">
      <InboxIcon />
    </Item.Media>
    <Item.Content>
      <Item.Title>Default Variant</Item.Title>
      <Item.Description>Transparent background with no border.</Item.Description>
    </Item.Content>
  </Item.Root>
  <Item.Root variant="outline">
    <Item.Media variant="icon">
      <InboxIcon />
    </Item.Media>
    <Item.Content>
      <Item.Title>Outline Variant</Item.Title>
      <Item.Description>Outlined style with a visible border.</Item.Description>
    </Item.Content>
  </Item.Root>
  <Item.Root variant="muted">
    <Item.Media variant="icon">
      <InboxIcon />
    </Item.Media>
    <Item.Content>
      <Item.Title>Muted Variant</Item.Title>
      <Item.Description>Muted background for secondary content.</Item.Description>
    </Item.Content>
  </Item.Root>
</div>
```

## Size

Use the `size` prop to change the size of the item. Available sizes are `default`, `sm`, and `xs`.

```svelte run
<script lang="ts">
  import InboxIcon from '@lucide/svelte/icons/inbox';
  import * as Item from '#lib/components/ui/item/index.js';
</script>

<div class="flex w-full max-w-md flex-col gap-6">
  <Item.Root variant="outline">
    <Item.Media variant="icon">
      <InboxIcon />
    </Item.Media>
    <Item.Content>
      <Item.Title>Default Size</Item.Title>
      <Item.Description>The standard size for most use cases.</Item.Description>
    </Item.Content>
  </Item.Root>
  <Item.Root variant="outline" size="sm">
    <Item.Media variant="icon">
      <InboxIcon />
    </Item.Media>
    <Item.Content>
      <Item.Title>Small Size</Item.Title>
      <Item.Description>A compact size for dense layouts.</Item.Description>
    </Item.Content>
  </Item.Root>
  <Item.Root variant="outline" size="xs">
    <Item.Media variant="icon">
      <InboxIcon />
    </Item.Media>
    <Item.Content>
      <Item.Title>Extra Small Size</Item.Title>
      <Item.Description>The most compact size available.</Item.Description>
    </Item.Content>
  </Item.Root>
</div>
```

## Icon

Use `Item.Media` with `variant="icon"` to display an icon.

```svelte run
<script lang="ts">
  import ShieldAlertIcon from '@lucide/svelte/icons/shield-alert';
  import * as Item from '#lib/components/ui/item/index.js';
  import { Button } from '#lib/components/ui/button/index.js';
</script>

<div class="flex w-full max-w-lg flex-col gap-6">
  <Item.Root variant="outline">
    <Item.Media variant="icon">
      <ShieldAlertIcon />
    </Item.Media>
    <Item.Content>
      <Item.Title>Security Alert</Item.Title>
      <Item.Description>New login detected from unknown device.</Item.Description>
    </Item.Content>
    <Item.Actions>
      <Button size="sm" variant="outline">Review</Button>
    </Item.Actions>
  </Item.Root>
</div>
```

## Link

Use the `child` snippet to render the item as a link. The hover and focus states will be applied to the anchor element.

```svelte run
<script lang="ts">
  import ChevronRightIcon from '@lucide/svelte/icons/chevron-right';
  import ExternalLinkIcon from '@lucide/svelte/icons/external-link';
  import * as Item from '#lib/components/ui/item/index.js';
</script>

<div class="flex w-full max-w-md flex-col gap-4">
  <Item.Root>
    {#snippet child({ props })}
      <a href="/" {...props}>
        <Item.Content>
          <Item.Title>Visit our documentation</Item.Title>
          <Item.Description>Learn how to get started with our components.</Item.Description>
        </Item.Content>
        <Item.Actions>
          <ChevronRightIcon class="size-4" />
        </Item.Actions>
      </a>
    {/snippet}
  </Item.Root>
  <Item.Root variant="outline">
    {#snippet child({ props })}
      <a href="/" target="_blank" rel="noopener noreferrer" {...props}>
        <Item.Content>
          <Item.Title>External resource</Item.Title>
          <Item.Description>Opens in a new tab with security attributes.</Item.Description>
        </Item.Content>
        <Item.Actions>
          <ExternalLinkIcon class="size-4" />
        </Item.Actions>
      </a>
    {/snippet}
  </Item.Root>
</div>
```
