# A flow that failed on a blank screen, captured 2026-12-23

The same three flows, simulator and Maestro **2.14.0** as `../maestro-2.14.0-ios27.2/`, run again
straight after that capture, this time asking only for a report:

```bash
maestro test --format junit --output report.xml --env LABEL=General .maestro/
```

The run also passed `--device <simulator id>` before `test`. Exit code `1`. With no
`--debug-output`, Maestro wrote the run's files to
`~/.maestro/tests/2026-12-23_163742/`. That folder is `tests/2026-12-23_163742/` here. The flow
files are in `../maestro-2.14.0-ios27.2/.maestro/`.

No test reads this folder. It is kept as the evidence for the second example ("The same message, a
different cause") in the guide at <https://qualflare.com/maestro-test-reporting/>.

## What happened

Two flows failed, and `report.xml` shows them alike: `status="ERROR"` and a bare `<failure>` with
an "Assertion is false" message.

| | `Settings fails on purpose` | `Settings opens` |
|---|---|---|
| Planned | yes | no |
| Message | `"This Text Does Not Exist 12345" is visible` | `"General" is visible` |
| `launchApp` in `commands.json` | `COMPLETED`, 2840 ms | `COMPLETED`, 2814 ms |
| Assertion in `commands.json` | `FAILED`, 17391 ms | `FAILED`, 20959 ms |
| Screenshot of the failed step | the Settings list, fully loaded | a blank white screen with only the status bar |
| `screen-hierarchy` file | 177 elements, 39 with a label | 119 elements, 11 with a label, none from the Settings list |

`Settings opens/logs/maestro.log` records the launch as completed at 16:39:08.091 and the failed
assertion at 16:39:29.042, with nothing in between but the start of the assertion. Its
`manifest.json` lists no crash report.

In the view tree of the blank screen, the one element named Settings sits under nodes named
`SBSwitcherWindow:Main` and `AppSwitcherContentView`. The view tree of the loaded screen has
neither.

`Settings opens` passed in the run before this one and in the seven runs of it that followed the
same day. Why the screen stayed blank this once is not known: the files here cannot say whether
the app, the simulator or the computer caused it, and the device log of the run was not kept.

## What is kept

Per flow: `commands.json`, `manifest.json` and `logs/maestro.log`; for the two failed flows also
the screenshot and the `screen-hierarchy` file of the failed step. The names of the two files of
`Settings opens` hold a literal `${LABEL}`: Maestro names them after the command as the flow wrote
it, not after the variable's value.

Not kept: the device logs (`logs/device-simulator.log` and `logs/device-xctest.log`, which
`manifest.json` still lists), the run's own `maestro.log`, which has home paths, and the
`xctest_runner` log.

## What was changed after the run

One value: the simulator's device ID is replaced by zeros
(`00000000-0000-0000-0000-000000000000`), in the `device` attribute of `report.xml` and twice in
entry 0 of each `commands.json`. Everything else is as Maestro wrote it.
