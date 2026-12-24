---
title: Input Group
description: Add addons, buttons, and helper content to inputs.
---

<script>
  import InstallCommand from '#lib/components/install-command.svelte';
</script>

```svelte run
<script lang="ts">
  import SearchIcon from '@lucide/svelte/icons/search';
  import * as InputGroup from '#lib/components/ui/input-group/index.js';
</script>

<InputGroup.Root class="max-w-xs">
  <InputGroup.Input placeholder="Search..." />
  <InputGroup.Addon>
    <SearchIcon />
  </InputGroup.Addon>
  <InputGroup.Addon align="inline-end">12 results</InputGroup.Addon>
</InputGroup.Root>
```

## Installation

<InstallCommand name="input-group" />

## Usage

```svelte
<script lang="ts">
  import * as InputGroup from '#lib/components/ui/input-group/index.js';
  import SearchIcon from '@lucide/svelte/icons/search';
</script>

<InputGroup.Root>
  <InputGroup.Input placeholder="Search..." />
  <InputGroup.Addon>
    <SearchIcon />
  </InputGroup.Addon>
  <InputGroup.Addon align="inline-end">
    <InputGroup.Button>Search</InputGroup.Button>
  </InputGroup.Addon>
</InputGroup.Root>
```

## Align

Use the `align` prop on `InputGroup.Addon` to position the addon. Always place the addon after the input in the markup, so focus works correctly.

### inline-start

Use `align="inline-start"` to position the addon at the start of the input. This is the default.

```svelte run
<script lang="ts">
  import SearchIcon from '@lucide/svelte/icons/search';
  import * as Field from '#lib/components/ui/field/index.js';
  import * as InputGroup from '#lib/components/ui/input-group/index.js';
</script>

<Field.Field class="max-w-sm">
  <Field.Label for="inline-start-input">Input</Field.Label>
  <InputGroup.Root>
    <InputGroup.Input id="inline-start-input" placeholder="Search..." />
    <InputGroup.Addon align="inline-start">
      <SearchIcon class="text-muted-foreground" />
    </InputGroup.Addon>
  </InputGroup.Root>
  <Field.Description>Icon positioned at the start.</Field.Description>
</Field.Field>
```

### inline-end

Use `align="inline-end"` to position the addon at the end of the input.

```svelte run
<script lang="ts">
  import EyeOffIcon from '@lucide/svelte/icons/eye-off';
  import * as Field from '#lib/components/ui/field/index.js';
  import * as InputGroup from '#lib/components/ui/input-group/index.js';
</script>

<Field.Field class="max-w-sm">
  <Field.Label for="inline-end-input">Input</Field.Label>
  <InputGroup.Root>
    <InputGroup.Input id="inline-end-input" type="password" placeholder="Enter password" />
    <InputGroup.Addon align="inline-end">
      <EyeOffIcon />
    </InputGroup.Addon>
  </InputGroup.Root>
  <Field.Description>Icon positioned at the end.</Field.Description>
</Field.Field>
```

### block-start

Use `align="block-start"` to position the addon above the input.

```svelte run
<script lang="ts">
  import CopyIcon from '@lucide/svelte/icons/copy';
  import FileCodeIcon from '@lucide/svelte/icons/file-code';
  import * as Field from '#lib/components/ui/field/index.js';
  import * as InputGroup from '#lib/components/ui/input-group/index.js';
</script>

<Field.Group class="max-w-sm">
  <Field.Field>
    <Field.Label for="block-start-input">Input</Field.Label>
    <InputGroup.Root class="h-auto">
      <InputGroup.Input id="block-start-input" placeholder="Enter your name" />
      <InputGroup.Addon align="block-start">
        <InputGroup.Text>Full Name</InputGroup.Text>
      </InputGroup.Addon>
    </InputGroup.Root>
    <Field.Description>Header positioned above the input.</Field.Description>
  </Field.Field>
  <Field.Field>
    <Field.Label for="block-start-textarea">Textarea</Field.Label>
    <InputGroup.Root>
      <InputGroup.Textarea
        id="block-start-textarea"
        placeholder="console.log('Hello, world!');"
        class="font-mono text-sm"
      />
      <InputGroup.Addon align="block-start">
        <FileCodeIcon class="text-muted-foreground" />
        <InputGroup.Text class="font-mono">script.js</InputGroup.Text>
        <InputGroup.Button size="icon-xs" class="ml-auto">
          <CopyIcon />
          <span class="sr-only">Copy</span>
        </InputGroup.Button>
      </InputGroup.Addon>
    </InputGroup.Root>
    <Field.Description>Header positioned above the textarea.</Field.Description>
  </Field.Field>
</Field.Group>
```

### block-end

Use `align="block-end"` to position the addon below the input.

```svelte run
<script lang="ts">
  import * as Field from '#lib/components/ui/field/index.js';
  import * as InputGroup from '#lib/components/ui/input-group/index.js';
</script>

<Field.Group class="max-w-sm">
  <Field.Field>
    <Field.Label for="block-end-input">Input</Field.Label>
    <InputGroup.Root class="h-auto">
      <InputGroup.Input id="block-end-input" placeholder="Enter amount" />
      <InputGroup.Addon align="block-end">
        <InputGroup.Text>USD</InputGroup.Text>
      </InputGroup.Addon>
    </InputGroup.Root>
    <Field.Description>Footer positioned below the input.</Field.Description>
  </Field.Field>
  <Field.Field>
    <Field.Label for="block-end-textarea">Textarea</Field.Label>
    <InputGroup.Root>
      <InputGroup.Textarea id="block-end-textarea" placeholder="Write a comment..." />
      <InputGroup.Addon align="block-end">
        <InputGroup.Text>0/280</InputGroup.Text>
        <InputGroup.Button variant="default" size="sm" class="ml-auto">Post</InputGroup.Button>
      </InputGroup.Addon>
    </InputGroup.Root>
    <Field.Description>Footer positioned below the textarea.</Field.Description>
  </Field.Field>
</Field.Group>
```
