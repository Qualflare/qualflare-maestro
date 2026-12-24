# Real Maestro output, captured 2026-12-23

Maestro CLI **2.14.0** (Homebrew) against the iOS Settings app on an **iPhone 17 simulator,
iOS 27.2**, with the flags the wrapper owns:

```bash
maestro test --format junit --output out/report.xml \
  --debug-output out/debug --flatten-debug-output \
  --env LABEL=General \
  .maestro/
```

The run also passed `--device <simulator id>` before `test`. Exit code `1` (one flow fails on
purpose). The three flows are the ones in
`../maestro-2.10.0-ios26.5/flows/`, byte for byte. Here they sit in `.maestro/`, the folder the
run read them from, so `report.xml` says `file=".maestro/…"` as Maestro wrote it. The run had no
`config.yaml`.

These are the files that the worked example in the guide at
<https://qualflare.com/maestro-test-reporting/> quotes.

Same **per-flow bundle layout** as the 2.10.0 capture:

```
debug/<flow name>/commands.json
debug/<flow name>/manifest.json          index of files only, no results ($schema artifact-manifest/v1)
debug/<flow name>/screenshots/step-NNN-<command>-<arg>.png
debug/<flow name>/logs/…                 not kept (device logs are MBs)
debug/<flow name>/screen-hierarchy/…     not kept (full view trees)
debug/maestro.log                        not kept (it has home paths)
debug/xctest_runner_<date_time>.log      not kept
```

`manifest.json` still lists the logs and the `screen-hierarchy` folder that are not kept.

## Compared with 2.10.0

Nothing the wrapper reads has changed:

- Every entry of every `commands.json` has the same keys as in the 2.10.0 capture, and the three
  flows ran the same commands with the same statuses, including the optional tap in
  `Settings opens` that ends `WARNED` with a screenshot.
- `manifest.json` has the same keys.
- `report.xml` has the same attributes on `<testsuite>` and `<testcase>`.

Entry 0 of each `commands.json` (`defineVariablesCommand`) lists two more variables than in
2.10.0. Both came from the shell that started Maestro, not from Maestro itself:
`MAESTRO_CLI_ANALYSIS_NOTIFICATION_DISABLED` and `MAESTRO_DRIVER_STARTUP_TIMEOUT`.

## What was changed after the run

One value: the simulator's device ID is replaced by zeros
(`00000000-0000-0000-0000-000000000000`). It stood in the `device` attribute of `report.xml` and
twice in entry 0 of each `commands.json` (`MAESTRO_DEVICE_UDID`). Everything else is as Maestro
wrote it.

The same flows were run again straight afterwards, and one of them failed for a different
reason: see `../maestro-2.14.0-ios27.2-blank-screen/`.
