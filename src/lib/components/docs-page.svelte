<script lang="ts" module>
  export { default as pre } from './code-block.svelte';
</script>

<script lang="ts">
  import type { Snippet } from 'svelte';
  import type { PluginData } from 'mdsvex';
  import { page } from '$app/state';
  import ArrowLeftIcon from '@lucide/svelte/icons/arrow-left';
  import ArrowRightIcon from '@lucide/svelte/icons/arrow-right';
  import ArrowUpRightIcon from '@lucide/svelte/icons/arrow-up-right';
  import CodeIcon from '@lucide/svelte/icons/code';
  import DocsToc from '#lib/components/docs-toc.svelte';
  import Seo from '#lib/components/seo.svelte';
  import { siteConfig } from '#lib/config.js';
  import { docsNav } from '#lib/navigation.js';
  import { Badge } from '#lib/components/ui/badge/index.js';
  import { Button } from '#lib/components/ui/button/index.js';

  // Wraps every markdown page. The frontmatter is passed as props.
  let {
    title,
    description,
    doc,
    api,
    plugin_data,
    children,
  }: {
    title: string;
    description: string;
    doc?: string;
    api?: string;
    plugin_data?: PluginData;
    children: Snippet;
  } = $props();

  const pages = docsNav.flatMap((group) => group.items);
  const index = $derived(pages.findIndex(({ href }) => href === page.url.pathname));
  const previous = $derived(pages[index - 1]);
  const next = $derived(pages[index + 1]);
  const component = $derived(page.url.pathname.match(/^\/docs\/components\/(.+)/)?.[1]);
  const headings = $derived(plugin_data?.toc?.headings ?? []);
</script>

<Seo {title} {description} />

<div class="flex">
  <article class="mx-auto flex w-full max-w-160 min-w-0 flex-col gap-6 px-4 py-6 md:px-0 lg:py-12">
    <header class="flex flex-col gap-2">
      <div class="flex items-start justify-between">
        <h1 class="text-3xl font-semibold tracking-tight">{title}</h1>
        <div class="flex gap-2">
          {#if previous}
            <Button
              variant="secondary"
              size="icon-sm"
              class="size-8 md:size-7"
              href={previous.href}
              aria-label="Previous page"
            >
              <ArrowLeftIcon />
            </Button>
          {/if}
          {#if next}
            <Button
              variant="secondary"
              size="icon-sm"
              class="size-8 md:size-7"
              href={next.href}
              aria-label="Next page"
            >
              <ArrowRightIcon />
            </Button>
          {/if}
        </div>
      </div>
      <p class="text-[1.05rem] text-balance text-muted-foreground sm:text-base md:max-w-[80%]">
        {description}
      </p>
      {#if doc || api || component}
        <div class="flex flex-wrap gap-2 pt-4">
          {#if doc}
            <Badge href={doc} target="_blank" rel="noreferrer" variant="secondary">
              Docs <ArrowUpRightIcon data-icon="inline-end" />
            </Badge>
          {/if}
          {#if api}
            <Badge href={api} target="_blank" rel="noreferrer" variant="secondary">
              API Reference <ArrowUpRightIcon data-icon="inline-end" />
            </Badge>
          {/if}
          {#if component}
            <Badge
              href="{siteConfig.github}/tree/main/src/lib/registry/ui/{component}"
              target="_blank"
              rel="noreferrer"
              variant="secondary"
            >
              Component Source <CodeIcon data-icon="inline-end" />
            </Badge>
          {/if}
        </div>
      {/if}
    </header>
    <div class="typeset">
      {@render children()}
    </div>
    <footer class="flex justify-between py-6">
      {#if previous}
        <Button variant="secondary" href={previous.href}>
          <ArrowLeftIcon data-icon="inline-start" />
          {previous.title}
        </Button>
      {/if}
      {#if next}
        <Button variant="secondary" href={next.href} class="ml-auto">
          {next.title}
          <ArrowRightIcon data-icon="inline-end" />
        </Button>
      {/if}
    </footer>
  </article>
  <aside class="sticky top-16 hidden h-[calc(100svh-4rem)] w-72 pt-8 xl:block">
    {#if headings.length}
      <DocsToc {headings} />
    {/if}
  </aside>
</div>
