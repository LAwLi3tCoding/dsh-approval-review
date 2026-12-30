# DSH compatibility

The current development target is **DSH 0.4.1-alpha.1**, the official npm `alpha`
version checked on 2026-12-30 (`latest` and `next` were 0.4.0-rc.2). The DSH development dependencies are pinned to that release so
tests exercise its actual APIs. The development Zod pin follows that host's 4.6.6
version to avoid incompatible schema types from a second version.

Zod is also a required runtime peer at **`^4.4.3`**. The shipped host bundle
imports it directly, so a development-only declaration is not enough for an
isolated installation. It remains external and is not added as a separate direct
dependency. Hosts with automatic peer installation disabled must provide this
peer explicitly in the profile's dependency environment.

DSH 0.2.2-rc.2 moved its own Zod from 4.4.3 to 4.6.6. The previous exact `4.4.3`
peer made a strict install of that host add a second Zod copy for the plugin, and
an exact `4.4.3 || 4.6.6` union failed the older host's strict install, because
that host resolves a newer Zod through its own `^4.4.3`. The caret peer accepts
whichever compatible Zod the host provides. In the strict-install smoke test the
plugin shares one Zod package with DSH 0.2.2-rc.2 (4.6.6), 0.2.2-rc.1 and
0.2.1-rc.2 (4.4.3), and 0.1.5-rc.3, both with its transitive newer Zod and with
an explicit top-level `zod: "4.4.3"` provider. The projection boundary uses each
schema's own validation method, so a mixed layout is not assumed to be an
identity conflict either.

DSH 0.2.2-rc.2 also added `@deepseek-ai/dsh-error` (peer of `dsh-llm`) and
`@deepseek-ai/dsh-attachment` (peer of `dsh-commands`); both are development
dependencies only. The plugin does not import them, and its runtime peers are
unchanged.

The existing older-host peer ranges are retained. The newer clauses admit the
0.2.1 and 0.2.2 prerelease lines, the 0.3.0 line is admitted by
`>=0.3.0-alpha.1 <0.3.1-0`, the 0.4.0 line by `>=0.4.0-alpha.1 <0.4.1-0`, and
the 0.4.1 line by `>=0.4.1-alpha.1 <0.4.2-0`. The upper bounds end in `-0`: the
host evaluates peers with `includePrerelease: true`, so `<0.3.1` or `<0.4.2`
alone would also admit unreviewed alpha and RC builds of the next minor. Each
clause names its own prerelease lower bound so ordinary npm peer resolution,
which does not set `includePrerelease`, also accepts the prereleases. The 0.3.1
line has no clause of its own and stays excluded.

## DSH 0.4.1-alpha.1 changes reviewed

- `@deepseek-ai/dsh-llm` 0.4.1-alpha.1 host packages now import message types
  from the `@deepseek-ai/dsh-llm/types` subpath and augment `MessageSourceMap`
  there. The plugin's `'approval-review'` source augmentation targeted the root
  module and merged only depending on program load order, so it now targets
  `@deepseek-ai/dsh-llm/types`, which every supported host (0.1.5 onward)
  exports. This is a type-only change.
- `session.eventAt` is still present on `Session` in 0.4.1-alpha.1 (deprecated,
  same signature); the plugin's five reads are unchanged.
- Session projection, `tools.guard` / `tools.restrict`, `tools/post-execute`,
  `approval/request` and `dsh-client-ui-slots` keep their signatures. The
  0.4.1-alpha.1 host packages call Cordis fiber helpers (`isLive`,
  `isDisposed`, `assertLive`) that need Cordis `~4.3.1-alpha.1`, so the
  development Cordis and schemastery pins follow that host
  (4.3.1-alpha.1 / 3.21.1-alpha.1).
- Cordis `~4.3.0` / `~4.3.1-alpha.1` and schemastery `~3.21.0` /
  `~3.21.1-alpha.1` stay within the `^4.0.2` and `^3.18.2` peers. Zod stays
  4.6.6, within `^4.4.3`.

## DSH 0.4.0-alpha.1 changes reviewed

- `session.eventAt` is still present on `Session` in 0.3.0-rc.5 and
  0.4.0-alpha.1, with the same signature and implementation
  (`this.data.eventAt(seq)`) as in 0.3.0-rc.1. It remains deprecated, and the
  plugin's five reads are unchanged.
- Session projection: `sessionProjections.snapshot(session)` keeps its
  signature; the 0.4.0-alpha.1 changes to `dsh-session-projection` are comments
  and private members. `dsh-session` adds deprecated `tool-workflow/*` event
  types for logs written by the retired workflow tool.
- Tools: `tools.guard`, `tools.restrict` and the `tools/post-execute` hook keep
  their signatures. `dsh-tool-registry-native` gained an optional `allow`
  config in 0.3.0-rc.5; only the test harness mounts it.
- Approval: the `approval/request` hook keeps its signature.
- Slots and client packages: `dsh-client-ui-slots` is unchanged; the
  `dsh-client-ui-conversation` and `dsh-client-ui-renderer` changes still
  typecheck.
- Cordis `~4.2.1` / `~4.2.2-alpha.3` and schemastery `~3.20.1` /
  `~3.20.2-alpha.3` stay within the `^4.0.2` and `^3.18.2` peers. Zod stays
  4.6.6, within `^4.4.3`.

The plugin source did not change, and neither did the test harnesses.

## DSH 0.3.0 changes reviewed

- `session.eventAt` is still present on `Session` in 0.3.0-alpha.1 and
  0.3.0-rc.1 (implemented by the new `dsh-session-store` package). It remains
  deprecated, as in 0.2.2, and the plugin's five reads are unchanged.
- Session responsibilities were split: `dsh-session` now holds types and log
  helpers, `dsh-session-store` owns live sessions, and projection state moved
  into the new `dsh-session-data` service, which `dsh-session-projection` now
  injects. `sessionProjections.snapshot(session)` still reads a real session and
  still returns the plugin's `approvalReview` view. `register` returns an
  awaitable that doubles as the legacy disposer; the plugin ignores the return
  value, as before.
- Tools: `tools.guard` and `tools.restrict` are unchanged. The native executor
  package `dsh-tool-executor-native` was replaced by
  `dsh-tool-registry-native`; only the test harness used it.
- Slots and client packages: `slots.register`/`slots.inject` and the client type
  augmentations still typecheck against 0.3.0-rc.1.
- Cordis 4.2.0 and schemastery 3.20.0 stay within the `^4.0.2` and `^3.18.2`
  peers. The Zod peer stays `^4.4.3`, which admits the host's 4.6.6.

The plugin source did not change. Test harnesses did: DSH 0.3 projection reads
require the session's data view, so the integration stand-in session exposes a
`readonlyView()` backed by in-memory session data, and the fixtures mount an
in-memory `sessionData` provider.

## API changes handled

- Tool results may be flat messages identified by `source.callId` instead of
  nested `tool-result` blocks. The audit trail and stop-on-rejection circuit
  breaker read both shapes, and reject conflicting result identities.
- Reviewer evidence declares its own `approval-review` message source instead
  of the removed catch-all `plugin` source.
- Modern subagents use `startActivation` rather than `start`. Passing the old
  `persona` and `toolFilter` fields to the new API would not enforce them.
  The adapter reserves a child ID, registers the recursion guard before
  creation, and installs the reviewer policy and hard tool restrictions in the
  host's awaited `agent/created` barrier before any child work is released.
- The modern child has both a scoped visibility restriction and an execution
  guard. Even a tool registered later in the child's own scope cannot execute
  outside the configured read-only subset of `read`, `glob`, and `grep`.
  Its complete, literal system prompt contains the reviewer policy. The
  parent's tools and prompt are unchanged.
- This modern path requires a local backend such as `spawn` or `fork`.
  Unsupported external providers and failed initialization follow the existing
  reviewer-failure policy; they do not receive an unrestricted fallback.
  Older hosts retain their capability-checked `start` path.

Cancellation, deadline, late-start disposal, and recursion-guard lifetime are
covered by regression tests. The latest-host native-execution test checks that
a child read runs, a dynamically registered child write is denied before its
body executes, the parent can still write, and the assembled reviewer prompt
contains the reviewer policy without inherited prompt text.

## Verification

Run `pnpm check` for TypeScript, the full test suite, and the checked-in host and
client bundles. The integration suite mounts the real approval service,
session-projection registry, and LLM runtime with a scripted model adapter.
The peer matrix accepts 0.3.0-alpha.1, 0.3.0-rc.1, 0.3.0-rc.5, 0.4.0-alpha.1, 0.4.0-rc.2 and 0.4.1-alpha.1 and rejects 0.3.1, 0.4.2 and 0.5.0 builds.

Live Jev tests require `TYPESAFE_API_KEY` and are skipped without it. A passing
local suite does not claim live model-provider or desktop UI testing. The
checked-in bundles support GitHub installs; merging does not publish a new npm
release. Restart DSH after installing an updated plugin build.

`pnpm test:package` additionally builds and packs the plugin, installs it in
fresh isolated dependency fixtures with no hoisting and strict peer checks,
and verifies import plus the real host's projection registration/validation.
It covers 0.4.1-alpha.1, 0.4.0-rc.2, 0.4.0-alpha.1, 0.3.0-rc.5, 0.3.0-rc.1, 0.3.0-alpha.1, 0.2.2-rc.2, 0.2.2-rc.1, 0.2.1-rc.2, and both older-host Zod layouts described above. The 0.3.0 and 0.4.x hosts build their session through `dsh-session-data` and `dsh-session-store`.
It needs registry access and pnpm, but runs no dependency install scripts or
live model calls. Set `PNPM_STORE_DIR` if the default pnpm store is unavailable.
To reproduce a packaging regression with an existing tarball, run
`node scripts/test-package.mjs /path/to/package.tgz`.

## Upstream contracts

- [Official 0.2.2-rc.2 source](https://github.com/deepseek-ai/deepseek-harness/tree/dsh-v0.2.2-rc.2)
- [Compatibility evaluator](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.2/packages/boot/app-boot/src/plugin-compatibility.ts)
- [Subagent activation service](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.2/packages/subagent/subagent/src/index.ts)
- [Subagent manager](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.2/packages/subagent/subagent/src/manager.ts)
- [Message source and tool-result shapes](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.2/packages/llm/llm/src/message.ts)
