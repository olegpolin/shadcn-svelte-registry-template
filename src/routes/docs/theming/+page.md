---
title: Theming
description: Use CSS variables to customize the look and feel of your application.
---

Components are styled with semantic colors such as `bg-primary` and `text-muted-foreground`. Each one is a CSS variable, so you can change the theme without editing the components.

## CSS variables

Change the variables in your global stylesheet. Values in `:root` are for light mode and values in `.dark` are for dark mode:

```css title="src/routes/layout.css"
:root {
  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);
}

.dark {
  --primary: oklch(0.922 0 0);
  --primary-foreground: oklch(0.205 0 0);
}
```

See the [shadcn-svelte theming docs](https://www.shadcn-svelte.com/docs/theming) for the full list of variables.
