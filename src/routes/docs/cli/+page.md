---
title: CLI
description: Use the shadcn-svelte CLI to add components to your project.
---

<script>
  import InstallCommand from '#lib/components/install-command.svelte';
</script>

## init

Set up a project. This installs dependencies, adds the `cn` util and creates the CSS variables. Use the preset from the [installation guide](/docs/installation):

```
npx shadcn-svelte@latest init --preset <preset>
```

## add

Add a component from a registry URL:

<InstallCommand name="button" />

See the [shadcn-svelte CLI docs](https://www.shadcn-svelte.com/docs/cli) for all commands and options.
