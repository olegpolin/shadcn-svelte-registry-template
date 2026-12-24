<script lang="ts">
  import ArrowUpRightIcon from '@lucide/svelte/icons/arrow-up-right';
  import Cards from '#lib/components/cards/cards.svelte';
  import Seo from '#lib/components/seo.svelte';
  import { Badge } from '#lib/components/ui/badge/index.js';
  import { Button } from '#lib/components/ui/button/index.js';

  const title = 'The Foundation for your Design System';
  const description =
    'Composable, accessible components with thoughtful defaults. Build your own component library with code you can customize, extend, and make your own.';
</script>

<Seo {title} {description} />

<section
  class="flex flex-col items-center gap-2 px-6 py-8 text-center md:pt-16 lg:pt-20 lg:pb-12 xl:gap-4"
>
  <Badge href="https://shadcn-svelte.com" target="_blank" rel="noreferrer" variant="secondary">
    Based on shadcn-svelte <ArrowUpRightIcon data-icon="inline-end" />
  </Badge>
  <h1
    class="max-w-4xl text-3xl font-semibold tracking-tight text-balance text-primary lg:leading-[1.1] xl:text-5xl xl:tracking-tighter"
  >
    {title}
  </h1>
  <p class="max-w-4xl text-balance sm:text-lg">{description}</p>
  <div class="flex flex-wrap justify-center gap-2 pt-2">
    <Button href="/docs/installation" size="lg" class="rounded-full px-3">Get Started</Button>
    <Button href="/docs/components" size="lg" variant="secondary" class="rounded-full px-3">
      View Components
    </Button>
  </div>
</section>

<Cards />
