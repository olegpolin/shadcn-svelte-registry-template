<script lang="ts">
  import type { ClassValue } from 'svelte/elements';
  import * as Card from '#lib/components/ui/card/index.js';
  import { Skeleton } from '#lib/components/ui/skeleton/index.js';

  let { class: className }: { class?: ClassValue } = $props();

  // The number of rows in each card.
  const columns = [
    [1, 3, 1, 5, 7],
    [5, 6, 1, 3, 1],
  ];
</script>

<div
  aria-hidden="true"
  class={[
    'absolute top-6 hidden w-170 grid-cols-2 gap-10 opacity-50 min-[137.5rem]:grid',
    className,
  ]}
>
  {#each columns as cards, column (column)}
    <div class="flex flex-col gap-10">
      {#each cards as rows, card (card)}
        <Card.Root>
          <Card.Header class="gap-2">
            <Skeleton class="h-5 w-2/3" />
            <Skeleton class="h-4 w-1/2" />
          </Card.Header>
          <Card.Content class="flex flex-col gap-4">
            {#each { length: rows }, row (row)}
              <Skeleton class="h-3 w-2/5" />
            {/each}
          </Card.Content>
          <Card.Footer>
            <Skeleton class="h-9 w-full" />
          </Card.Footer>
        </Card.Root>
      {/each}
    </div>
  {/each}
</div>
