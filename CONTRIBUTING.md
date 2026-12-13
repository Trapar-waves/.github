# Contributing to Trapar Waves

Thanks for taking the time to contribute. This document covers every repository
in the [Trapar-waves](https://github.com/Trapar-waves) organization unless a
repository says otherwise.

## Ways to contribute

- **Bug reports** — open an issue with the reproduction steps from the template.
- **Template requests** — open a *Template request* issue describing the stack
  and the use case.
- **Code changes** — fork, branch, and open a pull request.
- **Docs and translations** — READMEs ship in English, Chinese, Japanese, and
  Russian; fixes to any of them are welcome.

## Development setup

Every template is a pnpm project on Node.js 24 or newer.

```bash
git clone https://github.com/Trapar-waves/<repo>.git
cd <repo>
pnpm install
pnpm dev
```

Useful scripts, when the repository defines them:

```bash
pnpm dev      # local dev server
pnpm build    # production build
pnpm lint     # ESLint
pnpm test     # Vitest
```

## Workflow

1. Fork the repository and create a branch from `master`:
   `feat/<topic>`, `fix/<topic>`, or `docs/<topic>`.
2. Make the change. Keep pull requests focused — one concern per PR.
3. Run `pnpm lint` and `pnpm build` (plus `pnpm test` where tests exist).
4. Open the pull request and fill in the template: what changed, how you
   verified it, and whether the four-language documentation needs an update.

## Commit messages

Conventional Commits, lowercase summary, imperative mood:

```
type(scope): summary
```

Common types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`.

Examples:

```
feat(react-tailwind): add iconify offline fallback
fix(cli): handle registry timeout
docs(readme): sync Japanese translation
```

## Templates and metadata

A template repository keeps four copies of the same facts in sync. When you
change what a template is, update all of them:

| Where | What |
| --- | --- |
| `package.json` | `name`, `description`, `keywords`, `license`, `author`, `homepage` |
| `README.md` + `readme/README-{CN,JP,RU}.md` | the blockquote description and the feature list |
| `Trapar-waves/website` → `src/data/templates.ts` | catalog entry, stack, demo URL, OG image |
| `Trapar-waves/Captain` → `src/create-list.ts` | registry entry consumed by the CLI |

Template descriptions are a single sentence, English, ending with a period. Do
not add a second variant elsewhere.

## Community expectations

By participating you agree to the [Code of Conduct](./CODE_OF_CONDUCT.md).
Security issues follow [SECURITY.md](./SECURITY.md) instead of the issue tracker.
