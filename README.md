# Svelte + Vite

This template should help get you started developing with Svelte in Vite.

## Environment variables

Vite loads env files automatically. Copy `.env.example` to `.env.local` and edit the values for your machine.

Example:

```bash
cp .env.example .env.local
```

Use client-safe variables with the `VITE_` prefix, for example `VITE_API_URL`.

## GitFlow

Use these branch types:

- `main` for stable releases
- `develop` for integration work
- `feature/*` for new features
- `release/*` for release prep
- `hotfix/*` for urgent fixes on `main`

Typical flow:

1. Create a `feature/*` branch from `develop`.
2. Merge finished features back into `develop`.
3. Cut a `release/*` branch when `develop` is ready.
4. Merge the release into both `main` and `develop`.
5. Use `hotfix/*` only for production fixes on `main`.

## Render pipeline

This project is set up as a Render static site in [render.yaml](render.yaml).

How it works:

1. Render pulls the repo from your Git provider.
2. It runs `npm ci && npm run build`.
3. It publishes the `dist` folder.
4. The rewrite route sends SPA requests to `index.html`.

Set any Vite build-time env vars in Render as `VITE_*` variables, or define them in the Blueprint if they are not secrets.

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Svelte](https://marketplace.visualstudio.com/items?itemName=svelte.svelte-vscode).

## Need an official Svelte framework?

Check out [SvelteKit](https://github.com/sveltejs/kit#readme), which is also powered by Vite. Deploy anywhere with its serverless-first approach and adapt to various platforms, with out of the box support for TypeScript, SCSS, and Less, and easily-added support for mdsvex, GraphQL, PostCSS, Tailwind CSS, and more.

## Technical considerations

**Why use this over SvelteKit?**

- It brings its own routing solution which might not be preferable for some users.
- It is first and foremost a framework that just happens to use Vite under the hood, not a Vite app.

This template contains as little as possible to get started with Vite + Svelte, while taking into account the developer experience with regards to HMR and intellisense. It demonstrates capabilities on par with the other `create-vite` templates and is a good starting point for beginners dipping their toes into a Vite + Svelte project.

Should you later need the extended capabilities and extensibility provided by SvelteKit, the template has been structured similarly to SvelteKit so that it is easy to migrate.

**Why include `.vscode/extensions.json`?**

Other templates indirectly recommend extensions via the README, but this file allows VS Code to prompt the user to install the recommended extension upon opening the project.

**Why enable `checkJs` in the JS template?**

It is likely that most cases of changing variable types in runtime are likely to be accidental, rather than deliberate. This provides advanced typechecking out of the box. Should you like to take advantage of the dynamically-typed nature of JavaScript, it is trivial to change the configuration.

**Why is HMR not preserving my local component state?**

HMR state preservation comes with a number of gotchas! It has been disabled by default in both `svelte-hmr` and `@sveltejs/vite-plugin-svelte` due to its often surprising behavior. You can read the details [here](https://github.com/sveltejs/svelte-hmr/tree/master/packages/svelte-hmr#preservation-of-local-state).

If you have state that's important to retain within a component, consider creating an external store which would not be replaced by HMR.

```js
// store.js
// An extremely simple external store
import { writable } from 'svelte/store'
export default writable(0)
```
