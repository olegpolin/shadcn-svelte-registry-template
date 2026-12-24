<script lang="ts">
  import type { Component, Snippet } from 'svelte';
  import CopyButton from '#lib/components/copy-button.svelte';
  import { Button } from '#lib/components/ui/button/index.js';

  // Replaces every markdown code block. A block marked `run` also passes itself as `module`.
  let {
    code,
    title,
    module,
    children,
  }: { code: string; title?: string; module?: { default: Component }; children: Snippet } =
    $props();

  const Demo = $derived(module?.default);
  let expanded = $state(false);
</script>

{#if Demo}
  <div data-slot="component-preview" class="mt-4 mb-12 overflow-hidden rounded-2xl border">
    <div class="flex min-h-72 items-center justify-center p-10">
      <Demo />
    </div>
    <div class={['relative border-t bg-code', !expanded && 'max-h-28 overflow-hidden']}>
      <div inert={!expanded}>{@render children()}</div>
      {#if expanded}
        <CopyButton text={code} />
      {:else}
        <div
          class="absolute inset-0 flex items-center justify-center bg-linear-to-t from-code to-transparent pb-4"
        >
          <Button
            variant="outline"
            size="sm"
            class="bg-background dark:bg-background"
            onclick={() => (expanded = true)}
          >
            View Code
          </Button>
        </div>
      {/if}
    </div>
  </div>
{:else}
  <figure data-slot="code-block" class="relative -mx-1 mt-6 overflow-hidden rounded-2xl bg-code">
    {#if title}
      <figcaption class="border-b px-4 py-2.5 font-mono text-sm">{title}</figcaption>
    {/if}
    {@render children()}
    <CopyButton text={code} />
  </figure>
{/if}
