---
title: Skeleton
description: Use to show a placeholder while content is loading.
---

<script>
  import InstallCommand from '#lib/components/install-command.svelte';
</script>

```svelte run
<script lang="ts">
  import { Skeleton } from '#lib/components/ui/skeleton/index.js';
</script>

<div class="flex items-center gap-4">
  <Skeleton class="size-12 rounded-full" />
  <div class="flex flex-col gap-2">
    <Skeleton class="h-4 w-62.5" />
    <Skeleton class="h-4 w-50" />
  </div>
</div>
```

## Installation

<InstallCommand name="skeleton" />

## Usage

```svelte
<script lang="ts">
  import { Skeleton } from '#lib/components/ui/skeleton/index.js';
</script>

<Skeleton class="h-5 w-25 rounded-full" />
```

## Card

```svelte run
<script lang="ts">
  import * as Card from '#lib/components/ui/card/index.js';
  import { Skeleton } from '#lib/components/ui/skeleton/index.js';
</script>

<Card.Root class="w-full max-w-xs">
  <Card.Header>
    <Skeleton class="h-4 w-2/3" />
    <Skeleton class="h-4 w-1/2" />
  </Card.Header>
  <Card.Content>
    <Skeleton class="aspect-video w-full" />
  </Card.Content>
</Card.Root>
```
