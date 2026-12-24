<script lang="ts">
  import ArrowRightIcon from '@lucide/svelte/icons/arrow-right';
  import ArrowUpIcon from '@lucide/svelte/icons/arrow-up';
  import SearchIcon from '@lucide/svelte/icons/search';
  import * as AlertDialog from '#lib/components/ui/alert-dialog/index.js';
  import { Badge } from '#lib/components/ui/badge/index.js';
  import { ButtonGroup } from '#lib/components/ui/button-group/index.js';
  import { Button, buttonVariants } from '#lib/components/ui/button/index.js';
  import * as Card from '#lib/components/ui/card/index.js';
  import { Checkbox } from '#lib/components/ui/checkbox/index.js';
  import * as DropdownMenu from '#lib/components/ui/dropdown-menu/index.js';
  import * as Field from '#lib/components/ui/field/index.js';
  import * as InputGroup from '#lib/components/ui/input-group/index.js';
  import * as RadioGroup from '#lib/components/ui/radio-group/index.js';
  import { Switch } from '#lib/components/ui/switch/index.js';
  import { Textarea } from '#lib/components/ui/textarea/index.js';
</script>

<Card.Root>
  <Card.Content class="flex flex-col gap-6">
    <div class="flex gap-2">
      <Button>
        Button
        <ArrowRightIcon data-icon="inline-end" />
      </Button>
      <Button variant="secondary">Secondary</Button>
      <Button variant="outline">Outline</Button>
    </div>
    <Field.Group>
      <Field.Field>
        <InputGroup.Root>
          <InputGroup.Input placeholder="Name" aria-label="Name" />
          <InputGroup.Addon align="inline-end">
            <InputGroup.Text>
              <SearchIcon />
            </InputGroup.Text>
          </InputGroup.Addon>
        </InputGroup.Root>
      </Field.Field>
      <Field.Field>
        <Textarea placeholder="Message" aria-label="Message" class="resize-none" />
      </Field.Field>
    </Field.Group>
    <div class="flex items-center gap-2">
      <div class="flex gap-2">
        <Badge>Badge</Badge>
        <Badge variant="secondary">Secondary</Badge>
        <Badge variant="outline" class="hidden min-[125rem]:inline-flex">Outline</Badge>
      </div>
      <RadioGroup.Root value="apple" class="ml-auto flex w-fit gap-3" aria-label="Fruit preference">
        <RadioGroup.Item value="apple" aria-label="Apple" />
        <RadioGroup.Item value="banana" aria-label="Banana" />
      </RadioGroup.Root>
      <div class="flex gap-3">
        <Checkbox checked aria-label="Enable email alerts" />
        <Checkbox class="hidden min-[125rem]:flex" aria-label="Enable push alerts" />
      </div>
      <Switch checked class="min-[125rem]:hidden" aria-label="Enable compact notifications" />
    </div>
    <div class="flex items-center gap-4">
      <AlertDialog.Root>
        <AlertDialog.Trigger class={buttonVariants({ variant: 'outline' })}>
          Alert Dialog
        </AlertDialog.Trigger>
        <AlertDialog.Content size="sm">
          <AlertDialog.Header>
            <AlertDialog.Title>Allow accessory to connect?</AlertDialog.Title>
            <AlertDialog.Description>
              Do you want to allow the USB accessory to connect to this device and your data?
            </AlertDialog.Description>
          </AlertDialog.Header>
          <AlertDialog.Footer>
            <AlertDialog.Cancel>Don&apos;t allow</AlertDialog.Cancel>
            <AlertDialog.Action>Allow</AlertDialog.Action>
          </AlertDialog.Footer>
        </AlertDialog.Content>
      </AlertDialog.Root>
      <ButtonGroup class="ml-auto">
        <Button variant="outline">Button Group</Button>
        <DropdownMenu.Root>
          <DropdownMenu.Trigger
            class={buttonVariants({ variant: 'outline', size: 'icon' })}
            aria-label="Open quick actions"
          >
            <ArrowUpIcon />
          </DropdownMenu.Trigger>
          <DropdownMenu.Content align="end" side="top" class="w-40">
            <DropdownMenu.Group>
              <DropdownMenu.Label>Quick Actions</DropdownMenu.Label>
              <DropdownMenu.Item>Mute Conversation</DropdownMenu.Item>
              <DropdownMenu.Item>Mark as Read</DropdownMenu.Item>
              <DropdownMenu.Item>Block User</DropdownMenu.Item>
            </DropdownMenu.Group>
            <DropdownMenu.Separator />
            <DropdownMenu.Group>
              <DropdownMenu.Item variant="destructive">Delete Conversation</DropdownMenu.Item>
            </DropdownMenu.Group>
          </DropdownMenu.Content>
        </DropdownMenu.Root>
      </ButtonGroup>
      <Switch
        checked
        class="hidden min-[125rem]:inline-flex"
        aria-label="Enable advanced setting"
      />
    </div>
  </Card.Content>
</Card.Root>
