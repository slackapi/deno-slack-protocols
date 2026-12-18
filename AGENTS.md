# AGENTS.md

Guidance for agents working in this repository. This library implements the
protocol (the rules for communication) between the Slack CLI and the Slack app
SDKs. It is published as `@slack/protocols` on JSR and `deno_slack_protocols` on
deno.land/x, and `deno-slack-hooks` uses it under the hood.

`README.md` and `.github/` already cover what the library is for, running tests,
contributing, releases, and the PR and issue templates. Link to them instead of
duplicating them here.

## Writing style

- Do not use em dashes anywhere: prose, code, comments, commit messages, or PR
  text. Use a regular hyphen, "i.e."/"e.g.", or parentheses instead. Neither
  `deno fmt` nor `deno lint` checks for them, so hold the line manually.
- Write self-explanatory code. Do not add comments that restate what the code
  does. Comment only to explain a non-obvious edge case or the reason behind a
  decision.
- JSDoc on exported functions and the `Protocol` interface is consumer-facing
  API documentation, not inline how-it-works commentary, so it stays.

## Code conventions

- `src/mod.ts` holds the protocols. `getProtocolInterface()` reads the
  `--protocol` flag the CLI passes to a hook and returns the matching protocol,
  or `BaseProtocol` when the flag is missing or unknown.
- A named protocol is listed in `SUPPORTED_NAMED_PROTOCOLS` and `PROTOCOL_MAP`
  in `src/mod.ts`. `MessageBoundaryProtocol` (`message-boundaries`) is the only
  one today.
- `src/types.ts` defines the `Protocol` interface. `src/mock.ts` exports
  `MockProtocol`, built from `@std/testing/mock` spies, for SDK tests.
- Use `import type` for type-only imports and keep explicit `.ts` extensions on
  relative imports. Add external dependencies to the import map in `deno.jsonc`
  (`@std/assert`, `@std/cli`, `@std/testing`).

## Verifying changes

- Run `deno task test` before finishing. This is the gate CI enforces. It chains
  `deno fmt --check`, `deno lint`, and `deno test`. CI runs it on Deno `v1.x`
  and `v2.x`, so avoid APIs that only one of them has.
- Run a single test with the command below. Collect coverage with
  `deno task test:coverage`.

  ```sh
  deno test --allow-read --allow-net src/tests.ts --filter "<name>"
  ```

## Test mechanics

- All tests live in `src/tests.ts`, the only file in the `test.include` list in
  `deno.jsonc`. A new `<name>_test.ts` file is not picked up by `deno test`, so
  add new cases to `src/tests.ts`.
- Tests use `Deno.test` and group related cases with `t.step`. Spy on `console`
  methods with `@std/testing/mock` and restore the original at the end of the
  step.

## Repo-specific traps

- The root `mod.ts`, `mock.ts`, and `types.ts` are shims for deno.land that
  re-export `src/`. They are outside the `fmt` and `lint` include lists and are
  excluded from the JSR publish. Make changes in `src/`.
- `BaseProtocol` sends all logging and the hook response to stdout. When a hook
  is called with `--manifest`, its log methods are no-ops so stdout holds only
  the manifest JSON. Keep logging off stdout in that path.
- The public API is the exports listed in `deno.jsonc`: `.` (`src/mod.ts`),
  `./mock`, and `./types`. A change to them affects the Slack CLI and every SDK
  that speaks the protocol, so treat it as semver-relevant.

## Commits and PRs

- Maintainers' PR titles since #9 follow Conventional Commits (`feat:`,
  `chore:`, `docs:`, `ci:`), and squash merges keep the title as the commit
  message.
- Apply a `semver:patch` or `semver:minor` label to each PR. The maintainers
  guide also names `semver:major`, but the repo has no such label yet, so ask a
  maintainer before opening a breaking change.
- Open PRs using `.github/PULL_REQUEST_TEMPLATE.md`. For the full contribution
  and release process, see `.github/CONTRIBUTING.md` and
  `.github/maintainers_guide.md`.
