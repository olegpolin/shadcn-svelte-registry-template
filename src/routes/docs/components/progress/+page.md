---
title: Progress
description: Displays an indicator showing the completion progress of a task, typically displayed as a progress bar.
doc: https://bits-ui.com/docs/components/progress
api: https://bits-ui.com/docs/components/progress#api-reference
---

<script>
  import InstallCommand from '#lib/components/install-command.svelte';
</script>

```svelte run
<script lang="ts">
  import { onMount } from 'svelte';
  import { Progress } from '#lib/components/ui/progress/index.js';

  let value = $state(13);

  onMount(() => {
    const timer = setTimeout(() => (value = 66), 500);
    return () => clearTimeout(timer);
  });
</script>

<Progress {value} max={100} class="w-[60%]" aria-label="Loading" />
```

## Installation

<InstallCommand name="progress" />

## Usage

```svelte
<script lang="ts">
  import { Progress } from '#lib/components/ui/progress/index.js';
</script>

<Progress value={33} />
```

## Label

Use a `Field` component to add a label to the progress bar.

```svelte run
<script lang="ts">
  import * as Field from '#lib/components/ui/field/index.js';
  import { Progress } from '#lib/components/ui/progress/index.js';
</script>

<Field.Field class="w-full max-w-sm">
  <Field.Label for="progress-upload" class="w-full">
    <span>Upload progress</span>
    <span class="ml-auto font-normal text-muted-foreground tabular-nums">56%</span>
  </Field.Label>
  <Progress value={56} id="progress-upload" aria-label="Upload progress" />
</Field.Field>
```
