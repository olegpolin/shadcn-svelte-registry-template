<script lang="ts">
  import { Badge } from '#lib/components/ui/badge/index.js';
  import { Button } from '#lib/components/ui/button/index.js';
  import * as Card from '#lib/components/ui/card/index.js';
</script>

<Card.Root size="sm" class="pb-0 [--card-spacing:--spacing(4)]!">
  <Card.Header>
    <Card.Title>Analytics</Card.Title>
    <Card.Description>418.2K Visitors <Badge>+10%</Badge></Card.Description>
    <Card.Action>
      <Button variant="outline" size="sm">View Analytics</Button>
    </Card.Action>
  </Card.Header>
  <svg
    viewBox="0 0 100 86"
    preserveAspectRatio="none"
    class="aspect-[1/0.35] w-full fill-chart-1/30 stroke-chart-1"
    role="img"
    aria-label="Visitor trend"
  >
    <path
      d="M-1 87V52L18 40L36 46L54 70L72 50L101 49V87Z"
      stroke-width="1.5"
      vector-effect="non-scaling-stroke"
    />
  </svg>
</Card.Root>
