---
title: Components
description: All the components in this registry.
---

<script>
	import { components } from '#lib/navigation.js';
</script>

<div class="not-typeset mt-8 grid grid-cols-2 gap-4 md:grid-cols-3 lg:gap-x-16 lg:gap-y-6">
	{#each components as { title, href } (href)}
		<a {href} class="font-medium underline-offset-4 hover:underline">{title}</a>
	{/each}
</div>
