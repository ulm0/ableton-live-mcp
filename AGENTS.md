# AGENTS.md

Instructions for AI coding agents working in this repository.

**Follow [CONTRIBUTING.md](CONTRIBUTING.md).** It is the source of truth for setup, layout,
guidelines, commits and pull requests. Read it before changing anything; this file only adds what
matters most for agents.

## Always

1. **Update the skills for the MCP server.** Any change to a tool, resource, prompt, config
   setting or limitation also updates `skills/ableton-live/SKILL.md`, its digest
   `src/instructions.md`, and `README.md`, in the same change. Check that what they say is still
   true, not only that the tests pass.
2. **Bundle the skills in the MCP server.** Every skill in `skills/` ships with the server: it is
   imported as text and served as an MCP resource (like `live://guide`), it is in the npm package
   (`files` in `package.json`), and `test/e2e.mjs` checks the resource. A new skill gets all three.
3. **Run `npm test`** before you commit, and report its result faithfully.
4. **Use Conventional Commits** and explain the why in the commit body and pull request.
5. **Keep secrets and private links out** of code, commits, commit messages and pull request
   descriptions: no tokens, no personal data, no links to agent sessions.

## Never

- Weaken the security checks listed in CONTRIBUTING.md, or log or return `auth_token`.
- Skip, disable or loosen a test to get green.
- Push release tags or publish to npm yourself: releases are a maintainer's step.

## Useful facts

- The bundle runs in Live's Extension Host, a VM context without `global` or web globals:
  `npm test` includes `test/vm-context.mjs`, which loads `dist/extension.cjs` that way.
- Positions and durations are beats; mixer volume is 0-1 (0.85 = 0 dB).
- `test/e2e.mjs` checks every tool's annotations against a snapshot that counts every tool.
