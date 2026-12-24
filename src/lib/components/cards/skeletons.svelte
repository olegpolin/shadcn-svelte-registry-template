<script lang="ts">
	import type { ClassValue } from 'svelte/elements';
	import * as Card from '#lib/components/ui/card/index.js';
	import { Skeleton } from '#lib/components/ui/skeleton/index.js';

	let { class: className }: { class?: ClassValue } = $props();

	// The number of rows in each card.
	const columns = [
		[4, 2, 5, 3, 4],
		[2, 5, 3, 4, 3]
	];
</script>

<div
	aria-hidden="true"
	class={['absolute hidden w-170 grid-cols-2 gap-10 opacity-50 min-[137.5rem]:grid', className]}
>
	{#each columns as cards, column (column)}
		<div class="flex flex-col gap-10">
			{#each cards as rows, card (card)}
				<Card.Root>
					<Card.Header>
						<Skeleton class="h-5 w-2/3" />
						<Skeleton class="h-4 w-1/2" />
					</Card.Header>
					<Card.Content class="flex flex-col gap-3">
						{#each { length: rows }, row (row)}
							<Skeleton class="h-9" />
						{/each}
					</Card.Content>
					<Card.Footer>
						<Skeleton class="h-8 w-full" />
					</Card.Footer>
				</Card.Root>
			{/each}
		</div>
	{/each}
</div>
