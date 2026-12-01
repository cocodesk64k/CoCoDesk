# CoCoDesk — Team Melty

CoCoDesk is a graphical home for independent applications and games on a 64K Tandy Color Computer 2 with CoCoSDC. The shared visual identity is green-screen PMODE 4, simple windows, and readable fonts.

The integration goal is a dependable **CoCoDesk → application → CoCoDesk** cycle.

## Start a work session

1. Read [PROJECT_STATE.md](PROJECT_STATE.md) for the current checkpoint and next action.
2. Read [AGENTS.md](AGENTS.md) for the project working rules.
3. Open the relevant folder under [team](team).
4. Identify the exact source files and protected build before editing.
5. Record changed files, test evidence, open issues, and the next step before ending the session.

## Repository layout

| Location | Purpose |
| --- | --- |
| `team/` | Team Melty responsibilities and component workspaces |
| `team/<role>/source/` | Maintained component source |
| `team/<role>/disks/` | Disk images, paired with build and source provenance |
| `team/<role>/experiments/` | Clearly labeled experimental work |
| `team/<role>/tested/` | Preserved checkpoints with recorded test environment and results |
| `shared/` | Shared routines and their documented interfaces and consumers |
| `docs/` | Import instructions, decisions, build register, and session history |
| `tests/` | Test records and repeatable acceptance procedures |

## Initial status

Repository organization was initialized on November 30, 2026. Application source code and disk images still need to be imported and verified. Empty workspace folders are intentional; their presence is not evidence that a build has been uploaded or tested.

Import existing files methodically using [docs/IMPORT_GUIDE.md](docs/IMPORT_GUIDE.md). Preserve working versions and keep experimental successors separate.

## Development and acceptance

Keep emulator and physical-hardware results separate. A successful host inspection, accelerated XRoar run, normal-speed XRoar run, and physical CoCo 2 test each provide different evidence.

Use Git branches for development work and GitHub issues for bugs and tasks. Record exact commit IDs and build filenames when handing work between components.
