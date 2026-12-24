---
title: Installation
description: How to set up your project and add components.
---

<script>
  import InstallCommand from '#lib/components/install-command.svelte';
</script>

## Create a project

Create a SvelteKit project with Tailwind CSS. The default answers work for every prompt:

```
npx sv create my-app --add tailwindcss
cd my-app
```

## Initialize shadcn-svelte

Run `init` with the preset this registry uses, and accept the defaults:

```
npx shadcn-svelte@latest init --preset b2fA
```

## Add components

Add components using their registry URL. For example, to add the button:

<InstallCommand name="button" />

The command for each component is on its docs page. The npm packages and other components it needs are installed too.

You can then import it like this:

```svelte
<script lang="ts">
  import { Button } from '#lib/components/ui/button/index.js';
</script>

<Button>Click me</Button>
```
