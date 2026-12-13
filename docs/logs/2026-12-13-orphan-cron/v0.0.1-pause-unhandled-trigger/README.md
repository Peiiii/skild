# Stop the unhandled registry Cron trigger

## Problem and decision
Production emits `Handler does not export a scheduled() function` every minute. The named `scheduled` export is not registered on the default Hono handler. The task never executes its body. Keep its schedule empty rather than activate the existing potentially fifteen-minute catalog loop every minute. HTTP routes, data and secrets remain unchanged. This fixes an independent error source; it is not proof that an unspecified account quota warning is resolved.

## Behavior and usage
No automatic registry maintenance is invoked. Existing HTTP discovery/install/publish routes remain available. Re-enabling requires a bounded scheduled handler on the default module and actual scheduled-event verification.

```sh
pnpm -C workers/registry build
pnpm -C workers/registry typecheck
# Review schedules without changing application code:
wrangler triggers deploy --config workers/registry/wrangler.toml
```

## Validation and deployment
Configuration parses with an empty cron list. Typecheck, lint, fresh schedules readback, HTTP smoke and a post-change scheduled boundary are required. This is a trigger-only change: no migration, Worker code upload, CLI/console or npm release is applicable. Production application version is retained.

## Risk and rollback
The broken task did not run before this change. Restoring the old schedule alone reintroduces errors and is not a valid repair. Previous trigger was every minute; a future working maintenance design must be bounded before enabling it.

## Review and build boundary
This changes only triggers and documentation, not Worker TypeScript or the uploaded application version. The initial checkout dependencies were incomplete; the attempted build failed on missing esbuild 0.27.2 native package. A frozen, ignore-scripts dependency repair was stopped after its last package stalled. Application build is therefore not a release gate for this trigger-only change; no compiled artifact is uploaded. Config parsing, lint, typecheck, exact trigger readback, retained deployment identity and real HTTP/cron-boundary checks cover the actual change. Unrelated CLI/core edits are excluded.

## Status
Production trigger removal applied and read back successfully at 22:54 Asia/Shanghai; production application deployment unchanged. Typecheck and lint passed. Public /health returned 200 with {ok:true} after the change. Main checkout and fresh remote main matched commit 649383d. Runtime verification remains pending until propagation and the next hourly boundary; early analytics returned delayed Cron errors, so control-plane success is not runtime acceptance.


## Actual runtime acceptance
At 23:03 Asia/Shanghai, fresh production analytics contained a successful HTTP invocation after the 23:00 boundary and no Cron invocation after that boundary. REST still returned an empty schedule. Delayed errors at 22:54–22:58 remain in the private operations evidence and were not treated as failed propagation after acceptance. Public health returned 200. This closes the registry orphan-trigger defect; the account owner's separately reported latest warning remains unclassified. No ongoing observer or new automation remains for this scoped repair.
