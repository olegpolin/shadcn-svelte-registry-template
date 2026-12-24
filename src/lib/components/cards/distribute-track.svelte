<script lang="ts">
  import PlusIcon from '@lucide/svelte/icons/plus';
  import { Button } from '#lib/components/ui/button/index.js';
  import * as Card from '#lib/components/ui/card/index.js';
  import * as Empty from '#lib/components/ui/empty/index.js';
</script>

<Card.Root>
  <Card.Content>
    <Empty.Root class="p-4">
      <Empty.Media variant="icon" class="size-10 [&_svg]:size-5">
        <PlusIcon />
      </Empty.Media>
      <Empty.Header>
        <Empty.Title class="text-lg">Distribute Track</Empty.Title>
        <Empty.Description class="px-1">
          Upload your first master to start reaching listeners on Spotify, Apple Music, and more.
        </Empty.Description>
      </Empty.Header>
      <Empty.Content>
        <Button>Create Release</Button>
      </Empty.Content>
    </Empty.Root>
  </Card.Content>
</Card.Root>
