# Security Policy

## Supported versions

Only the latest release gets security fixes. Upgrade to it before reporting, and check whether
the issue still reproduces there.

| Version | Supported |
| ------- | --------- |
| 1.0.x   | Yes       |
| < 1.0   | No        |

## Reporting a vulnerability

**Do not open a public issue, pull request or discussion for a security problem.**

Report it privately through GitHub's
[private vulnerability reporting](https://github.com/ulm0/ableton-live-mcp/security/advisories/new)
(the repository's **Security** tab → **Report a vulnerability**).

Please include:

- the version of the extension, Ableton Live and your operating system;
- the relevant `config.json` settings (`port`, `read_only`, `disabled_tools`, whether
  `auth_token` is set — **never the token itself**);
- the steps or a proof of concept that reproduces the issue, such as the HTTP requests sent to
  the endpoint;
- what an attacker gains, and from where (another local program, a web page in a browser,
  another user on the same computer, ...).

This is a volunteer-maintained project, so responses are best effort. You can expect an
acknowledgement, then a fix in a new release. The advisory is published once that release is
out. If you would like credit in the advisory, say so in your report.

## Scope

The extension runs an MCP server inside Live's Extension Host, on `127.0.0.1` only. The
[Security section of the README](README.md#security) describes the protections it relies on.
Reports that bypass any of these are in scope:

- the `Host`/`Origin` checks that stop DNS-rebinding and cross-site requests from browsers;
- the bearer-token check on `/mcp` when `auth_token` is set;
- `read_only` and `disabled_tools`, including reaching a switched-off tool through `batch`;
- the refusal to serve `/mcp` when `config.json` has an invalid security setting;
- the request size limit and other handling of malformed requests;
- reading or writing files outside the locations a tool is documented to use (for example
  preset files outside the extension's `presets` folder);
- secrets or file paths leaking through `/health`, error messages or logs.

Out of scope:

- anything that requires already being able to read or write your files as your user, for
  example reading the plaintext `auth_token` from `config.json`;
- what a connected MCP client does with tools it was legitimately given, including the
  destructive and open-world tools listed in the README; use `read_only` or `disabled_tools` to
  restrict them;
- vulnerabilities in Ableton Live, the Extension Host or the Ableton Extensions SDK; report
  those to Ableton;
- vulnerabilities in third-party dependencies that this project does not make exploitable.
  Report those upstream; a report showing that one is reachable through this extension is
  welcome here.
