---
title: Input
description: A text input component for forms and user data entry with built-in styling and accessibility features.
---

<script>
  import InstallCommand from '#lib/components/install-command.svelte';
</script>

```svelte run
<script lang="ts">
  import * as Field from '#lib/components/ui/field/index.js';
  import { Input } from '#lib/components/ui/input/index.js';
</script>

<Field.Field class="max-w-xs">
  <Field.Label for="input-demo-api-key">API Key</Field.Label>
  <Input id="input-demo-api-key" type="password" placeholder="sk-..." />
  <Field.Description>Your API key is encrypted and stored securely.</Field.Description>
</Field.Field>
```

## Installation

<InstallCommand name="input" />

## Usage

```svelte
<script lang="ts">
  import { Input } from '#lib/components/ui/input/index.js';
</script>

<Input />
```

## Field

Use `Field.Field`, `Field.Label`, and `Field.Description` to create an input with a label and description.

```svelte run
<script lang="ts">
  import * as Field from '#lib/components/ui/field/index.js';
  import { Input } from '#lib/components/ui/input/index.js';
</script>

<Field.Field class="max-w-xs">
  <Field.Label for="input-field-username">Username</Field.Label>
  <Input id="input-field-username" type="text" placeholder="Enter your username" />
  <Field.Description>Choose a unique username for your account.</Field.Description>
</Field.Field>
```

## Field Group

Use `Field.Group` to show multiple `Field.Field` blocks and to build forms.

```svelte run
<script lang="ts">
  import * as Field from '#lib/components/ui/field/index.js';
  import { Button } from '#lib/components/ui/button/index.js';
  import { Input } from '#lib/components/ui/input/index.js';
</script>

<Field.Group class="max-w-xs">
  <Field.Field>
    <Field.Label for="fieldgroup-name">Name</Field.Label>
    <Input id="fieldgroup-name" placeholder="Jordan Lee" />
  </Field.Field>
  <Field.Field>
    <Field.Label for="fieldgroup-email">Email</Field.Label>
    <Input id="fieldgroup-email" type="email" placeholder="name@example.com" />
    <Field.Description>We'll send updates to this address.</Field.Description>
  </Field.Field>
  <Field.Field orientation="horizontal">
    <Button type="reset" variant="outline">Reset</Button>
    <Button type="submit">Submit</Button>
  </Field.Field>
</Field.Group>
```

## Disabled

Use the `disabled` prop to disable the input. To style the disabled state, add the `data-disabled` attribute to the `Field.Field` component.

```svelte run
<script lang="ts">
  import * as Field from '#lib/components/ui/field/index.js';
  import { Input } from '#lib/components/ui/input/index.js';
</script>

<Field.Field data-disabled class="max-w-xs">
  <Field.Label for="input-demo-disabled">Email</Field.Label>
  <Input id="input-demo-disabled" type="email" placeholder="Email" disabled />
  <Field.Description>This field is currently disabled.</Field.Description>
</Field.Field>
```

## Invalid

Use the `aria-invalid` prop to mark the input as invalid. To style the invalid state, add the `data-invalid` attribute to the `Field.Field` component.

```svelte run
<script lang="ts">
  import * as Field from '#lib/components/ui/field/index.js';
  import { Input } from '#lib/components/ui/input/index.js';
</script>

<Field.Field data-invalid class="max-w-xs">
  <Field.Label for="input-invalid">Invalid Input</Field.Label>
  <Input id="input-invalid" placeholder="Error" aria-invalid />
  <Field.Description>This field contains validation errors.</Field.Description>
</Field.Field>
```
