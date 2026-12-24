---
title: Card
description: Displays a card with header, content, and footer.
---

<script>
  import InstallCommand from '#lib/components/install-command.svelte';
</script>

```svelte run
<script lang="ts">
  import * as Card from '#lib/components/ui/card/index.js';
  import { Button } from '#lib/components/ui/button/index.js';
  import { Input } from '#lib/components/ui/input/index.js';
  import { Label } from '#lib/components/ui/label/index.js';
</script>

<Card.Root class="w-full max-w-sm">
  <Card.Header>
    <Card.Title>Login to your account</Card.Title>
    <Card.Description>Enter your email below to login to your account</Card.Description>
    <Card.Action>
      <Button variant="link">Sign Up</Button>
    </Card.Action>
  </Card.Header>
  <Card.Content>
    <form id="login-form">
      <div class="flex flex-col gap-6">
        <div class="grid gap-2">
          <Label for="email">Email</Label>
          <Input id="email" type="email" placeholder="m@example.com" required />
        </div>
        <div class="grid gap-2">
          <div class="flex items-center">
            <Label for="password">Password</Label>
            <a href="/" class="ml-auto inline-block text-sm underline-offset-4 hover:underline">
              Forgot your password?
            </a>
          </div>
          <Input id="password" type="password" required />
        </div>
      </div>
    </form>
  </Card.Content>
  <Card.Footer class="flex-col gap-2">
    <Button type="submit" form="login-form" class="w-full">Login</Button>
    <Button variant="outline" class="w-full">Login with Google</Button>
  </Card.Footer>
</Card.Root>
```

## Installation

<InstallCommand name="card" />

## Usage

```svelte
<script lang="ts">
  import * as Card from '#lib/components/ui/card/index.js';
</script>

<Card.Root>
  <Card.Header>
    <Card.Title>Card Title</Card.Title>
    <Card.Description>Card Description</Card.Description>
    <Card.Action>Card Action</Card.Action>
  </Card.Header>
  <Card.Content>
    <p>Card Content</p>
  </Card.Content>
  <Card.Footer>
    <p>Card Footer</p>
  </Card.Footer>
</Card.Root>
```

## Size

Use the `size="sm"` prop to set the size of the card to small. The small size variant uses smaller spacing.

```svelte run
<script lang="ts">
  import ChevronRightIcon from '@lucide/svelte/icons/chevron-right';
  import * as Card from '#lib/components/ui/card/index.js';
  import { Button } from '#lib/components/ui/button/index.js';

  const featureName = 'Scheduled reports';
  const steps = [
    'Choose a schedule (daily, or weekly).',
    'Send to channels or specific teammates.',
    'Include charts, tables, and key metrics.',
  ];
</script>

<Card.Root size="sm" class="mx-auto w-full max-w-xs">
  <Card.Header>
    <Card.Title>{featureName}</Card.Title>
    <Card.Description>Weekly snapshots. No more manual exports.</Card.Description>
  </Card.Header>
  <Card.Content>
    <ul class="grid gap-2 py-2 text-sm">
      {#each steps as step (step)}
        <li class="flex gap-2">
          <ChevronRightIcon class="mt-0.5 size-4 shrink-0 text-muted-foreground" />
          <span>{step}</span>
        </li>
      {/each}
    </ul>
  </Card.Content>
  <Card.Footer class="flex-col gap-2">
    <Button size="sm" class="w-full">Set up scheduled reports</Button>
    <Button variant="outline" size="sm" class="w-full">See what's new</Button>
  </Card.Footer>
</Card.Root>
```
