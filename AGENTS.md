# TV box

Turns any x64 PC with Windows 11 IoT LTSC into a TV box: a launcher that is the Windows shell, setup scripts, a phone remote and GitHub releases. Boxes update themselves from those releases, so a bad one reaches every TV. The repository is public.

Where to look:

- [docs/CODEMAP.md](docs/CODEMAP.md): each area's files, names to search, tests and log lines, and recipes for the usual changes (a catalog field, a setup setting, a Settings section, a job verb).
- [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md): 1 a new machine, 3 the everyday loop, 4 merging, 5 releases, 6 the test VM, 7 the rules in detail, 8 open items. [docs/SPEC.md](docs/SPEC.md): decisions.
- [launcher/README.md](launcher/README.md), [setup/README.md](setup/README.md): how each part works. [docs/CATALOG.md](docs/CATALOG.md): the app catalog's fields.

## Verify

- After a change: `launcher\dev\Test-Quick.ps1` (build and 3 test projects; `-Only LauncherTests`; `-Ui` adds the UI self-test and audit). Before a merge: `Test-All.ps1`.
- A UI change: `Test-Quick.ps1 -Ui`, then look at every screen it touches with `launcher\dev\Test-Ui.ps1 -Shots settings/wifi,menu-alerts -ShotSize 1536x864` (a 4K TV at 250%), at full size for details. The audit catches rules, not how it looks. Every view is registered in the audit walker (`launcher/ui/audit.js`).
- A release: the VM checks its changes call for (DEVELOPMENT.md section 6). `setup\test\Test-ReleaseInVm.ps1 -Candidate -Build` before, when the launcher or setup changed; `-UpdateFrom <previous>` after, when the updater or setup's scripts did. The owner is told to update only after them. The VM was deleted on 5 Nov 2026: rebuild it first.
- On Linux: only `dotnet build` and `node launcher/dev/linux/test-ui.mjs`. Say what was not tested there (DEVELOPMENT.md section 1, "On Linux").

## Rules

- Commit and push only to `claude/multimedia-device-software-23aqa5`, the main branch, unless the owner says otherwise.
- Release with `launcher\dev\New-Release.ps1`, never with a `v*` tag pushed by hand: a tag cannot be moved, so a failed release uses up its number. Release notes are baked into `update.json`: get them right first.
- Every change to a box goes into a script under `setup/`, so a clean install gets it too.
- No passwords, keys, IPs, MACs, SSIDs or serials in commits.
- Hardware varies (x64 only; AMD, NVIDIA or Intel; S3 or Modern Standby; any TV): detect, never hard-code.
- **TV safety:** never bind a TV automatically, test power only with the owner there, and touch only this box's TV. The dev box may be the owner's TV: show nothing on its screen during a test.
- **Rights:** the launcher never runs elevated, and nothing elevated or SYSTEM reads or writes a place the user can write. Windows that run as administrator take the controller through the input helper only (`--input-helper`, started by the `\HTPC\Input` task; CODEMAP, "Controller"). Windows' permission prompt still cannot, by design: never build a way around it.
- `.ps1` files stay ASCII and run on Windows PowerShell 5.1. Write commit messages to a file without a BOM.
- The code keeps its own compact style: run no formatter on it (Prettier, CSharpier), and check that your tool does not do it by itself. After a scripted edit, `git diff --stat` must show exactly the files meant to change.
- Merge one branch at a time in a scratch worktree (`launcher\dev\Merge-Branch.ps1`), keep both sides of a conflict, and test before the main branch moves. Commit nothing while `git grep -n '^<<<<<<< '` finds anything.
- A flaky test is fixed at its cause, never by a longer wait.
- After a test, no launcher, VM or `msedge` on a test profile may still run.

## With the owner

- Put any command he must run inside the question itself. Small batches, a blocking bug first and alone. Check everything yourself before giving him something to test.
- Product decisions are his (SPEC.md). Do not propose again what was settled, such as waking from S3 with the controller.
- His findings come in bursts: answer every point in a numbered table with its status, and say plainly what was and was not tested.
- Near a usage limit, slow down. Never stop a helper abruptly: have it commit its work in progress with a status per item.
- Never handle his tokens or passwords: he enters them himself.
