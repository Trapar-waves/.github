<p align="center">
  <img src="https://raw.githubusercontent.com/Trapar-waves/website/master/public/logo-color.svg" width="96" alt="Trapar Waves logo" />
</p>

<h1 align="center">Trapar Waves</h1>

<p align="center"><strong>Project templates that ride the trapar.</strong></p>

<p align="center">
  Carefully crafted React, Vue, CLI, and LLM project templates on the Rstack ecosystem.
</p>

<p align="center">
  <a href="https://trapar-waves.github.io/website/"><img alt="Website" src="https://img.shields.io/badge/website-trapar--waves.github.io-4F46E5?style=flat-square" /></a>
  <a href="https://trapar-waves.github.io/website/docs/"><img alt="Docs" src="https://img.shields.io/badge/docs-read-06B6D4?style=flat-square" /></a>
  <a href="https://www.npmjs.com/org/trapar-waves"><img alt="npm" src="https://img.shields.io/badge/npm-@trapar--waves-CB3837?style=flat-square&logo=npm" /></a>
  <a href="https://github.com/Trapar-waves/create-trapar-waves/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-join-181717?style=flat-square&logo=github" /></a>
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-0F172A?style=flat-square" /></a>
</p>

## Quick start

```bash
pnpm create trapar-waves
```

The CLI asks for a project name, lets you pick a template, and pulls the newest
tarball straight from the npm registry. No global install, no template cache to
invalidate.

## Templates

| Template | Stack | Demo |
| --- | --- | --- |
| [react-tailwind](https://github.com/Trapar-waves/react-tailwind) | React 19 · Tailwind CSS 4 · Rsbuild · Iconify | [demo](https://trapar-waves.github.io/react-tailwind/) |
| [react-mantine-tailwind](https://github.com/Trapar-waves/react-mantine-tailwind) | React · Mantine · Tailwind CSS · Rsbuild | [demo](https://trapar-waves.github.io/react-mantine-tailwind/) |
| [react-tanstack](https://github.com/Trapar-waves/react-tanstack) | React · TanStack Router · TanStack Query · Tailwind CSS | [demo](https://trapar-waves.github.io/react-tanstack/) |
| [react-antd-pro](https://github.com/Trapar-waves/react-antd-pro) | React · Ant Design Pro · TanStack Query · Rsbuild | [demo](https://trapar-waves.github.io/react-antd-pro/) |
| [react-three-maplibre](https://github.com/Trapar-waves/react-three-maplibre) | React Three Fiber · MapLibre · AntV L7 | [demo](https://trapar-waves.github.io/react-three-maplibre/) |
| [react-visgl-maplibre](https://github.com/Trapar-waves/react-visgl-maplibre) | Deck.gl · MapLibre · React | [demo](https://trapar-waves.github.io/react-visgl-maplibre/) |
| [vue-tailwind](https://github.com/Trapar-waves/vue-tailwind) | Vue 3 · Tailwind CSS 4 · Rsbuild | [demo](https://trapar-waves.github.io/vue-tailwind/) |
| [cli-template](https://github.com/Trapar-waves/cli-template) | TypeScript · tsup · consola · picocolors | — |
| [llm-template](https://github.com/Trapar-waves/llm-template) | Vercel AI SDK · Zod · Vitest | — |

## How the pieces fit

| Layer | Repository | Role |
| --- | --- | --- |
| Registry | [Captain](https://github.com/Trapar-waves/Captain) | Holds every template's name, description, and package |
| CLI | [create-trapar-waves](https://github.com/Trapar-waves/create-trapar-waves) | Reads the registry, prompts, and scaffolds a project |
| Templates | the nine template repositories above | The actual starting points |
| Catalog | [website](https://github.com/Trapar-waves/website) | Showcase, docs, live demos, and build status |

```
Captain (registry)
      │
      ▼
create-trapar-waves (CLI) ──► your project
      │
      ▼
templates ...
```

## Community

- Read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request.
- Found a vulnerability? See [SECURITY.md](./SECURITY.md) — never file it publicly.
- Questions, template ideas, and show-and-tell belong in
  [Discussions](https://github.com/Trapar-waves/create-trapar-waves/discussions).

## Links

- Website — https://trapar-waves.github.io/website/
- Docs — https://trapar-waves.github.io/website/docs/
- Discussions — https://github.com/Trapar-waves/create-trapar-waves/discussions
- npm — https://www.npmjs.com/org/trapar-waves

---

<p align="center">
  Named after the trapar waves of Eureka Seven — we just build templates that ride them.
</p>
