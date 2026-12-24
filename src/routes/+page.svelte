<script lang="ts">
	import Cards from '#lib/components/cards/cards.svelte';
	import Seo from '#lib/components/seo.svelte';
	import { Button } from '#lib/components/ui/button/index.js';

	const title = 'The Foundation for your Design System';
	const description =
		'A set of beautifully designed components that you can customize, extend, and build on. Start here then make it your own. Open Source. Open Code.';
</script>

<Seo {title} {description} />

<section
	class="flex flex-col items-center gap-2 px-6 py-8 text-center md:pt-16 lg:pt-20 lg:pb-12 xl:gap-4"
>
	<h1
		class="max-w-4xl text-3xl font-semibold tracking-tight text-balance text-primary xl:text-5xl xl:tracking-tighter"
	>
		{title}
	</h1>
	<p class="max-w-4xl text-balance sm:text-lg">{description}</p>
	<div class="flex gap-2 pt-2">
		<Button href="/docs/installation" size="lg" class="rounded-full px-3">Get Started</Button>
		<Button href="/docs/components" size="lg" variant="secondary" class="rounded-full px-3">
			View Components
		</Button>
	</div>
</section>

<Cards />
