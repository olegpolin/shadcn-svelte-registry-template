<script lang="ts">
  import { page } from '$app/state';
  import { docsNav } from '#lib/navigation.js';
  import type { LayoutProps } from './$types';

  let { children }: LayoutProps = $props();
</script>

<div class="flex flex-1 items-start px-2">
  <div class="sticky top-18 hidden h-[calc(100svh-10rem)] w-72 shrink-0 lg:block">
    <div class="absolute top-12 right-2 h-full w-px bg-border mask-y-from-90%"></div>
    <nav
      aria-label="Docs"
      class="no-scrollbar h-full w-56 scroll-fade overflow-y-auto pt-10 pl-2.5 text-[0.8rem] font-medium"
    >
      {#each docsNav as group (group.title)}
        <div class="flex flex-col items-start gap-0.5 p-2">
          <p class="flex h-8 items-center px-2 text-xs text-muted-foreground">{group.title}</p>
          {#each group.items as item (item.href)}
            {const current = $derived(item.href === page.url.pathname)}
            <a
              href={item.href}
              aria-current={current ? 'page' : undefined}
              {@attach current && ((link) => link.scrollIntoView({ block: 'nearest' }))}
              class="flex h-7.5 scroll-my-20 items-center rounded-lg px-2 hover:bg-accent aria-[current]:bg-accent"
            >
              {item.title}
            </a>
          {/each}
        </div>
      {/each}
    </nav>
  </div>
  <div class="min-w-0 flex-1">{@render children()}</div>
</div>
