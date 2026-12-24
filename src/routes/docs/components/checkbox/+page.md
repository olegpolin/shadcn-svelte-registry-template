---
title: Checkbox
description: A control that allows the user to toggle between checked and not checked.
doc: https://bits-ui.com/docs/components/checkbox
api: https://bits-ui.com/docs/components/checkbox#api-reference
---

<script>
  import InstallCommand from '#lib/components/install-command.svelte';
</script>

```svelte run
<script lang="ts">
  import * as Field from '#lib/components/ui/field/index.js';
  import { Checkbox } from '#lib/components/ui/checkbox/index.js';
  import { Label } from '#lib/components/ui/label/index.js';
</script>

<Field.Group class="max-w-sm">
  <Field.Field orientation="horizontal">
    <Checkbox id="terms-checkbox" name="terms-checkbox" />
    <Label for="terms-checkbox">Accept terms and conditions</Label>
  </Field.Field>
  <Field.Field orientation="horizontal">
    <Checkbox id="terms-checkbox-2" name="terms-checkbox-2" checked />
    <Field.Content>
      <Field.Label for="terms-checkbox-2">Accept terms and conditions</Field.Label>
      <Field.Description>By clicking this checkbox, you agree to the terms.</Field.Description>
    </Field.Content>
  </Field.Field>
  <Field.Field orientation="horizontal" data-disabled>
    <Checkbox id="toggle-checkbox" name="toggle-checkbox" disabled />
    <Field.Label for="toggle-checkbox">Enable notifications</Field.Label>
  </Field.Field>
  <Field.Label>
    <Field.Field orientation="horizontal">
      <Checkbox id="toggle-checkbox-2" name="toggle-checkbox-2" aria-label="Enable notifications" />
      <Field.Content>
        <Field.Title>Enable notifications</Field.Title>
        <Field.Description>You can enable or disable notifications at any time.</Field.Description>
      </Field.Content>
    </Field.Field>
  </Field.Label>
</Field.Group>
```

## Installation

<InstallCommand name="checkbox" />

## Usage

```svelte
<script lang="ts">
  import { Checkbox } from '#lib/components/ui/checkbox/index.js';
</script>

<Checkbox />
```

## Invalid State

Set `aria-invalid` on the checkbox and `data-invalid` on the field wrapper to show the invalid styles.

```svelte run
<script lang="ts">
  import * as Field from '#lib/components/ui/field/index.js';
  import { Checkbox } from '#lib/components/ui/checkbox/index.js';
</script>

<Field.Group class="mx-auto w-56">
  <Field.Field orientation="horizontal" data-invalid>
    <Checkbox id="terms-checkbox-invalid" name="terms-checkbox-invalid" aria-invalid="true" />
    <Field.Label for="terms-checkbox-invalid">Accept terms and conditions</Field.Label>
  </Field.Field>
</Field.Group>
```

## Basic

Pair the checkbox with `Field.Field` and `Field.Label` for proper layout and labeling.

```svelte run
<script lang="ts">
  import * as Field from '#lib/components/ui/field/index.js';
  import { Checkbox } from '#lib/components/ui/checkbox/index.js';
</script>

<Field.Group class="mx-auto w-56">
  <Field.Field orientation="horizontal">
    <Checkbox id="terms-checkbox-basic" name="terms-checkbox-basic" />
    <Field.Label for="terms-checkbox-basic">Accept terms and conditions</Field.Label>
  </Field.Field>
</Field.Group>
```

## Description

Use `Field.Content` and `Field.Description` for helper text.

```svelte run
<script lang="ts">
  import * as Field from '#lib/components/ui/field/index.js';
  import { Checkbox } from '#lib/components/ui/checkbox/index.js';
</script>

<Field.Group class="mx-auto w-72">
  <Field.Field orientation="horizontal">
    <Checkbox id="terms-checkbox-desc" name="terms-checkbox-desc" checked />
    <Field.Content>
      <Field.Label for="terms-checkbox-desc">Accept terms and conditions</Field.Label>
      <Field.Description>
        By clicking this checkbox, you agree to the terms and conditions.
      </Field.Description>
    </Field.Content>
  </Field.Field>
</Field.Group>
```

## Disabled

Use the `disabled` prop to prevent interaction and add the `data-disabled` attribute to the `<Field.Field>` component for disabled styles.

```svelte run
<script lang="ts">
  import * as Field from '#lib/components/ui/field/index.js';
  import { Checkbox } from '#lib/components/ui/checkbox/index.js';
</script>

<Field.Group class="mx-auto w-56">
  <Field.Field orientation="horizontal" data-disabled>
    <Checkbox id="toggle-checkbox-disabled" name="toggle-checkbox-disabled" disabled />
    <Field.Label for="toggle-checkbox-disabled">Enable notifications</Field.Label>
  </Field.Field>
</Field.Group>
```
