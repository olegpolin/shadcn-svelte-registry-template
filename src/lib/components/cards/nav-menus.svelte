<script lang="ts">
  import ActivityIcon from '@lucide/svelte/icons/activity';
  import ArrowLeftRightIcon from '@lucide/svelte/icons/arrow-left-right';
  import BellIcon from '@lucide/svelte/icons/bell';
  import BookOpenIcon from '@lucide/svelte/icons/book-open';
  import Building2Icon from '@lucide/svelte/icons/building-2';
  import CalendarIcon from '@lucide/svelte/icons/calendar';
  import ChartBarIcon from '@lucide/svelte/icons/chart-bar';
  import ChartLineIcon from '@lucide/svelte/icons/chart-line';
  import CreditCardIcon from '@lucide/svelte/icons/credit-card';
  import FileTextIcon from '@lucide/svelte/icons/file-text';
  import GlobeIcon from '@lucide/svelte/icons/globe';
  import HelpCircleIcon from '@lucide/svelte/icons/help-circle';
  import MessageSquareIcon from '@lucide/svelte/icons/message-square';
  import PaletteIcon from '@lucide/svelte/icons/palette';
  import PieChartIcon from '@lucide/svelte/icons/pie-chart';
  import ShieldIcon from '@lucide/svelte/icons/shield';
  import TargetIcon from '@lucide/svelte/icons/target';
  import TrendingUpIcon from '@lucide/svelte/icons/trending-up';
  import UserIcon from '@lucide/svelte/icons/user';
  import WalletIcon from '@lucide/svelte/icons/wallet';
  import { Button } from '#lib/components/ui/button/index.js';
  import * as Card from '#lib/components/ui/card/index.js';

  const sections = [
    {
      label: 'Planning',
      items: [
        { title: 'Documents', icon: FileTextIcon },
        { title: 'Budget', icon: WalletIcon },
        { title: 'Reports', icon: ChartBarIcon },
        { title: 'Goals', icon: TargetIcon },
        { title: 'Calendar', icon: CalendarIcon },
      ],
    },
    {
      label: 'Support',
      items: [
        { title: 'Help Center', icon: HelpCircleIcon },
        { title: 'Docs', icon: BookOpenIcon },
        { title: 'Contact Us', icon: MessageSquareIcon },
        { title: 'Status', icon: ActivityIcon },
        { title: 'Community', icon: GlobeIcon },
      ],
    },
    {
      label: 'Overview',
      items: [
        { title: 'Analytics', icon: ChartLineIcon, isActive: true },
        { title: 'Transactions', icon: ArrowLeftRightIcon },
        { title: 'Investments', icon: TrendingUpIcon },
        { title: 'Accounts', icon: Building2Icon },
        { title: 'Spending', icon: PieChartIcon },
      ],
    },
    {
      label: 'Account',
      items: [
        { title: 'Profile', icon: UserIcon },
        { title: 'Billing', icon: CreditCardIcon, isActive: true },
        { title: 'Notifications', icon: BellIcon },
        { title: 'Security', icon: ShieldIcon },
        { title: 'Appearance', icon: PaletteIcon },
      ],
    },
  ];
</script>

<div class="grid grid-cols-2 gap-4 xl:gap-6">
  {#each sections as section (section.label)}
    <Card.Root class={['gap-1 p-2', section.label === 'Overview' && 'max-xl:order-first']}>
      <p class="-mb-1 flex h-8 items-center px-3 text-xs font-medium text-muted-foreground">
        {section.label}
      </p>
      {#each section.items as item (item.title)}
        <Button
          variant={item.isActive ? 'secondary' : 'ghost'}
          class="justify-start gap-2 px-2 font-normal"
        >
          <item.icon />
          {item.title}
        </Button>
      {/each}
    </Card.Root>
  {/each}
</div>
