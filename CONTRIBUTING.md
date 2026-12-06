# Contributing

Thanks for helping with Ableton Live MCP. This file is for people and for AI coding agents alike;
agents also read [AGENTS.md](AGENTS.md), which points back here.

For security problems, do not open an issue or pull request: follow [SECURITY.md](SECURITY.md).

## Setup

- Node.js 24.16 or newer (CI and releases use Node 26), npm 11.
- Ableton Live 12.4.5 or newer, only for trying changes in Live; the tests do not need it.

```bash
npm ci
```

The Ableton Extensions SDK and CLI are not on npm: they come from the tarballs in `vendor/`. To
upgrade them, replace the tarballs, point `package.json` at the new files, and run `npm install`.

## Layout

| Path | What it is |
| ---- | ---------- |
| `src/extension.ts` | Extension entry point: starts the server inside Live's Extension Host |
| `src/server.ts` | The MCP server: tools, resources, prompts, HTTP endpoint |
| `src/prompts.ts` | MCP prompts (step-by-step instructions written with the real tools) |
| `src/instructions.md` | Short digest of the skill, sent as MCP server instructions on `initialize` |
| `skills/` | Agent skills, one folder each with a `SKILL.md` |
| `build.ts` | esbuild bundle into `dist/extension.cjs` (`.md` files are imported as text) |
| `test/` | E2E tests against a mock Extension Host, the bare-VM bundle check, the live smoke test |
| `vendor/` | Ableton Extensions SDK and CLI tarballs |

## Develop

```bash
npm start          # dev build, then run the extension in Live (extensions-cli run)
npm run build      # type-check and production bundle
npm run package    # production bundle and the .ablx
npm test           # dev build, E2E tests and the bare-VM bundle check
```

`node test/live-smoke.mjs` checks every tool family against a running Live with the extension
loaded. Run it when a change touches how the server talks to Live.

## Guidelines

### Keep the skills up to date

The skills in `skills/` are part of the product: they teach agents how to use this server. Every
change that adds, removes, renames or changes the behavior of a tool, resource, prompt, config
setting, unit or limitation must update the skills in the same pull request:

- `skills/ableton-live/SKILL.md`, the full guide;
- `src/instructions.md`, its short digest (the test keeps it at 27 lines or fewer);
- `README.md` (tool tables, Resources, Prompts, Configuration, Limitations).

`npm test` fails when a tool is missing from README.md's tool tables or from `SKILL.md`, but it
cannot tell whether what they say is still true. Read the affected sections and fix them.

### Bundle the skills in the MCP server

A skill that only lives in the repository does not reach most users. Every skill is shipped
with the server:

- the server imports it as text (see `SKILL` in `src/server.ts`) and serves it as an MCP resource
  without its front matter, as `live://guide` does for `skills/ableton-live`;
- the `skills/` folder is in the npm package (`files` in `package.json`), so it can be installed
  as an agent skill from there too;
- `test/e2e.mjs` checks that the resource returns the skill's text.

When you add a skill, add all three, and document it in README.md's Skills and Resources
sections.

### Tools, prompts and resources

- Give every tool explicit annotations (the `READ`, `SET`, ... presets in `src/server.ts`) and add
  it to the annotation snapshot in `test/e2e.mjs`, whose tool count must match.
- Tools that write must respect `read_only` and `disabled_tools`, including through `batch`.
- Times and positions are beats, as everywhere else in the API. Return ids the other tools take.
- Errors the caller can fix are `UsageError`s with a message that says what to do instead.
- Write a prompt's tool calls as `` `tool_name {json}` ``: the tests run every call without a
  `"<...>"` placeholder.

### Code

- TypeScript, strict. `npm run build` must type-check cleanly.
- Comment why, not what, and keep comments true when the code changes.
- Add or update tests in `test/e2e.mjs` (and the mock in `test/mock-host.cjs`) with every
  behavior change.
- Don't add runtime dependencies lightly: everything is bundled into one file that runs in Live's
  Extension Host, which has no `global` and no web globals (see `build.ts`).

### Security

The server listens on `127.0.0.1` only and guards against DNS rebinding and cross-site requests.
Don't weaken the `Host`/`Origin` checks, the bearer-token check, `read_only`, `disabled_tools` or
the request limits. Never log or return secrets such as `auth_token`.

## Commits and pull requests

- Branch from `main` and open a pull request against it. Pull requests are squash-merged.
- Use [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`,
  `test:`, `ci:`, `chore:`, `build:`, with an optional scope (`ci(release): ...`).
- Explain in the pull request what changed and why, and how you tested it.
- `npm test` must pass.
- Keep secrets, tokens, personal data and links to private sessions or tools out of commits,
  commit messages and pull request descriptions.
- Dependency updates come from Renovate; review them like any other pull request.

## Releasing

Maintainers release by setting the same version in `package.json` and `manifest.json`, merging
that, then pushing a matching `vX.Y.Z` tag. The release workflow publishes to npm and creates the
GitHub Release; see [Releasing](README.md#releasing) in the README.
