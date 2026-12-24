---
title: Select
description: Displays a list of options for the user to pick from—triggered by a button.
doc: https://bits-ui.com/docs/components/select
api: https://bits-ui.com/docs/components/select#api-reference
---

<script>
  import InstallCommand from '#lib/components/install-command.svelte';
</script>

```svelte run
<script lang="ts">
  import * as Select from '#lib/components/ui/select/index.js';

  const fruits = [
    { value: 'apple', label: 'Apple' },
    { value: 'banana', label: 'Banana' },
    { value: 'blueberry', label: 'Blueberry' },
    { value: 'grapes', label: 'Grapes' },
    { value: 'pineapple', label: 'Pineapple' },
  ];

  let value = $state('');
</script>

<Select.Root type="single" name="favoriteFruit" items={fruits} bind:value>
  <Select.Trigger class="w-full max-w-48" aria-label="Fruit">
    <Select.Value placeholder="Select a fruit" />
  </Select.Trigger>
  <Select.Content>
    <Select.Group>
      <Select.Label>Fruits</Select.Label>
      {#each fruits as fruit (fruit.value)}
        <Select.Item value={fruit.value} label={fruit.label}>
          {fruit.label}
        </Select.Item>
      {/each}
    </Select.Group>
  </Select.Content>
</Select.Root>
```

## Installation

<InstallCommand name="select" />

## Usage

```svelte
<script lang="ts">
  import * as Select from '#lib/components/ui/select/index.js';
</script>

<Select.Root type="single">
  <Select.Trigger class="w-[180px]">
    <Select.Value placeholder="Select a theme" />
  </Select.Trigger>
  <Select.Content>
    <Select.Item value="light">Light</Select.Item>
    <Select.Item value="dark">Dark</Select.Item>
    <Select.Item value="system">System</Select.Item>
  </Select.Content>
</Select.Root>
```

`Select.Value` renders the label of the selected item, falling back to `placeholder` when nothing is selected.

Pass `items` to `Select.Root` to keep showing the label after the menu closes. Otherwise the trigger shows the raw value:

```svelte
<script lang="ts">
  import * as Select from '#lib/components/ui/select/index.js';

  const themes = [
    { value: 'light', label: 'Light' },
    { value: 'dark', label: 'Dark' },
    { value: 'system', label: 'System' },
  ];
</script>

<Select.Root type="single" items={themes}>
  <Select.Trigger class="w-[180px]">
    <Select.Value placeholder="Select a theme" />
  </Select.Trigger>
  <Select.Content>
    {#each themes as theme (theme.value)}
      <Select.Item value={theme.value}>{theme.label}</Select.Item>
    {/each}
  </Select.Content>
</Select.Root>
```

## Groups

Use `Select.Group`, `Select.Label`, and `Select.Separator` to organize items.

```svelte run
<script lang="ts">
  import * as Select from '#lib/components/ui/select/index.js';

  const fruits = [
    { value: 'apple', label: 'Apple' },
    { value: 'banana', label: 'Banana' },
    { value: 'blueberry', label: 'Blueberry' },
  ];

  const vegetables = [
    { value: 'carrot', label: 'Carrot' },
    { value: 'broccoli', label: 'Broccoli' },
    { value: 'spinach', label: 'Spinach' },
  ];

  let value = $state('');
</script>

<Select.Root type="single" items={[...fruits, ...vegetables]} bind:value>
  <Select.Trigger class="w-full max-w-48" aria-label="Fruit">
    <Select.Value placeholder="Select a fruit" />
  </Select.Trigger>
  <Select.Content>
    <Select.Group>
      <Select.Label>Fruits</Select.Label>
      {#each fruits as fruit (fruit.value)}
        <Select.Item value={fruit.value} label={fruit.label}>{fruit.label}</Select.Item>
      {/each}
    </Select.Group>
    <Select.Separator />
    <Select.Group>
      <Select.Label>Vegetables</Select.Label>
      {#each vegetables as vegetable (vegetable.value)}
        <Select.Item value={vegetable.value} label={vegetable.label}>{vegetable.label}</Select.Item>
      {/each}
    </Select.Group>
  </Select.Content>
</Select.Root>
```

## Disabled

```svelte run
<script lang="ts">
  import * as Select from '#lib/components/ui/select/index.js';

  const fruits = [
    { value: 'apple', label: 'Apple' },
    { value: 'banana', label: 'Banana' },
    { value: 'blueberry', label: 'Blueberry' },
    { value: 'grapes', label: 'Grapes' },
    { value: 'pineapple', label: 'Pineapple' },
  ];

  let value = $state('');
</script>

<Select.Root type="single" items={fruits} bind:value disabled>
  <Select.Trigger class="w-full max-w-48" aria-label="Fruit">
    <Select.Value placeholder="Select a fruit" />
  </Select.Trigger>
  <Select.Content>
    <Select.Group>
      {#each fruits as fruit (fruit.value)}
        <Select.Item value={fruit.value} label={fruit.label}>
          {fruit.label}
        </Select.Item>
      {/each}
    </Select.Group>
  </Select.Content>
</Select.Root>
```

## Invalid

Add `data-invalid` to `Field.Field` and `aria-invalid` to `Select.Trigger` to show an error state.

```svelte run
<script lang="ts">
  import * as Field from '#lib/components/ui/field/index.js';
  import * as Select from '#lib/components/ui/select/index.js';

  const fruits = [
    { value: 'apple', label: 'Apple' },
    { value: 'banana', label: 'Banana' },
    { value: 'blueberry', label: 'Blueberry' },
  ];

  let value = $state('');
</script>

<Field.Field data-invalid class="w-full max-w-48">
  <Field.Label for="fruit">Fruit</Field.Label>
  <Select.Root type="single" items={fruits} bind:value>
    <Select.Trigger id="fruit" aria-invalid>
      <Select.Value placeholder="Select a fruit" />
    </Select.Trigger>
    <Select.Content>
      <Select.Group>
        {#each fruits as fruit (fruit.value)}
          <Select.Item value={fruit.value} label={fruit.label}>{fruit.label}</Select.Item>
        {/each}
      </Select.Group>
    </Select.Content>
  </Select.Root>
  <Field.Error>Please select a fruit.</Field.Error>
</Field.Field>
```
