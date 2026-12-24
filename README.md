# shadcn-svelte-registry-template

A template for creating your own [shadcn-svelte](https://www.shadcn-svelte.com) component registry.

**[View the live site](https://shadcn-svelte-registry-template.vercel.app)**

[![The home page of the template](static/showcase.png)](https://shadcn-svelte-registry-template.vercel.app)

## Getting started

Create a repository with GitHub's **Use this template** button, then:

```sh
npm install
npm run dev
```

## Make it yours

- **Name and URL:** `name` and `homepage` in `registry.json`. The install commands in the docs use this URL.
- **GitHub link:** `src/lib/config.ts`
- **Theme and fonts:** `src/routes/layout.css`. To use a [preset](https://www.shadcn-svelte.com/create), run `npx shadcn-svelte@latest init --preset <preset>`, accept the defaults and put the same preset in `src/routes/docs/installation/+page.md`.
- **Home page:** `src/routes/+page.svelte` and `src/lib/components/cards`
- **Introduction and footer:** `src/routes/docs/+page.md` and `src/lib/components/site-footer.svelte`
- **Images:** `static/showcase.png`, also used for link previews, and `src/lib/assets/favicon.svg`

## Add a component

1. Put its files in `src/lib/registry/ui/<name>`. To start from a shadcn-svelte component, run `npx shadcn-svelte@latest add <name>`.

2. Add it to `items` in `registry.json`:

   ```json
   {
     "name": "skeleton",
     "type": "registry:ui",
     "title": "Skeleton",
     "description": "Use to show a placeholder while content is loading.",
     "registryDependencies": [],
     "files": [
       { "path": "src/lib/registry/ui/skeleton/skeleton.svelte", "type": "registry:file" },
       { "path": "src/lib/registry/ui/skeleton/index.ts", "type": "registry:file" }
     ]
   }
   ```

   List every file, with the type `registry:hook` for hooks in `src/lib/registry/hooks`. If it uses another component, add that to `registryDependencies`, for example `"local:button"`. Components that the CLI adds along with it need their own entries. npm packages are detected automatically.

3. Add a docs page at `src/routes/docs/components/<name>/+page.md`, with a `title` and `description` like the existing pages. Add `doc` and `api` links to show them as badges. It appears in the sidebar and search automatically.

   A code block marked `run` is shown as a live preview with its code:

   ````md
   ```svelte run
   <script lang="ts">
     import { Button } from '#lib/components/ui/button/index.js';
   </script>

   <Button>Click me</Button>
   ```
   ````

To remove a component, delete its files, its docs page and its entry in `registry.json`. Remove it from the `registryDependencies` of other components too. `npm run check` and `npm run build` point out any imports that are left, except in code blocks without `run`.

## Imports

Always import components from `#lib/components/ui`, the path they have in the projects that install them. The `imports` field in `package.json` points it to `src/lib/registry/ui`. Import hooks from `#lib/registry/hooks`.

## Build and deploy

```sh
npm run build
```

This generates the registry in `static/r`, then builds the site. Deploy it like any [SvelteKit app](https://svelte.dev/docs/kit/adapters). Anyone can then add your components:

```sh
npx shadcn-svelte@latest add https://your-site.com/r/button.json
```

To try it locally first, run `npm run registry:build` and `npm run dev`, then use `http://localhost:5173/r/button.json`.

Read the [registry docs](https://www.shadcn-svelte.com/docs/registry) to learn more about registries.
