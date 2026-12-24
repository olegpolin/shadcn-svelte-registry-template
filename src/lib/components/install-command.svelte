<script lang="ts" module>
  const runners = { pnpm: 'pnpm dlx', npm: 'npx', yarn: 'yarn dlx', bun: 'bun x' };

  // Shared, so the choice is kept while navigating.
  let packageManager = $state('npm');
</script>

<script lang="ts">
  import TerminalIcon from '@lucide/svelte/icons/terminal';
  import CopyButton from '#lib/components/copy-button.svelte';
  import { siteConfig } from '#lib/config.js';
  import * as Tabs from '#lib/components/ui/tabs/index.js';

  let { name }: { name: string } = $props();

  const args = $derived(`shadcn-svelte@latest add ${siteConfig.url}/r/${name}.json`);
</script>

<Tabs.Root
  bind:value={packageManager}
  class="relative -mx-1 mt-6 gap-0 overflow-hidden rounded-2xl bg-code"
>
  <div class="flex items-center gap-2 border-b border-border/50 px-3 py-1">
    <div class="flex size-4 items-center justify-center rounded-[1px] bg-foreground opacity-70">
      <TerminalIcon class="size-3 text-code" />
    </div>
    <Tabs.List class="bg-transparent p-0">
      {#each Object.keys(runners) as manager (manager)}
        <Tabs.Trigger
          value={manager}
          class="h-7 px-2 font-mono text-foreground data-active:border-input data-active:bg-accent group-data-[variant=default]/tabs-list:data-active:shadow-none"
        >
          {manager}
        </Tabs.Trigger>
      {/each}
    </Tabs.List>
  </div>
  {#each Object.entries(runners) as [manager, runner] (manager)}
    <Tabs.Content value={manager}>
      <pre class="no-scrollbar overflow-x-auto px-4 py-3.5 font-mono">{runner} {args}</pre>
      <CopyButton text="{runner} {args}" />
    </Tabs.Content>
  {/each}
</Tabs.Root>
