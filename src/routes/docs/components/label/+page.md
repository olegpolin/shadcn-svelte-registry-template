---
title: Label
description: Renders an accessible label associated with controls.
doc: https://bits-ui.com/docs/components/label
api: https://bits-ui.com/docs/components/label#api-reference
---

<script>
  import InstallCommand from '#lib/components/install-command.svelte';
</script>

```svelte run
<script lang="ts">
  import { Checkbox } from '#lib/components/ui/checkbox/index.js';
  import { Label } from '#lib/components/ui/label/index.js';
</script>

<div class="flex gap-2">
  <Checkbox id="terms" />
  <Label for="terms">Accept terms and conditions</Label>
</div>
```

## Installation

<InstallCommand name="label" />

## Usage

```svelte
<script lang="ts">
  import { Label } from '#lib/components/ui/label/index.js';
</script>

<Label for="email">Your email address</Label>
```

For form fields, use the [Field](/docs/components/field) component, which includes a label, description and error message.
