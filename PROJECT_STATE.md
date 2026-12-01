# CoCoDesk current project state

Updated: November 30, 2026 (America/Boise).

## Current checkpoint

The GitHub connection successfully created the initial README on main, and the file was read back from GitHub. This setup adds the Team Melty workspace folders, import guidance, session records, build register, and test templates.

**Only documentation and workspace placeholders have been imported. Application source, disk images, and tested binaries have not been imported.**

## Working priorities

1. Import the first exact source/package supplied by the project owner.
2. Preserve the original bytes and record provenance, version, and hashes.
3. Inspect the package and identify which files belong together.
4. Record known test evidence without upgrading historical reports into new passes.
5. Select the next development task against that verified snapshot.

## Team workspaces

| Role | Workspace | Responsibility |
| --- | --- | --- |
| Coco | team/coco | Coordination, current state, decisions, release evidence |
| New Jax | team/jax | CoCoDesk shell, GUI, fonts, windows, navigation |
| Link | team/link | Disk services, CoCoSDC, loaders, launch and return |
| Nora | team/nora | Word processor, documents, rendering |
| Callie | team/callie | Calendar and appointments |
| Tally | team/tally | Calculator and arithmetic |
| VEXI | team/vexi | veXring |
| Cardi | team/cardi | Five Card |
| CrawlX | team/crawlx | CrawlX |
| Gruntley | team/gruntley | Gruntley game workstream |
| Ramona | team/ramona | Memory, compatibility, stability review |

## Test standing

Repository setup is not a software release. No assembler, emulator, or physical-hardware tests were run as part of setup. See docs/BUILD_REGISTER.md for explicitly historical reports awaiting source matching.

## Next session

Read this file and docs/SESSION_LOG.md, then import one supplied component package using docs/IMPORT_GUIDE.md. Record the exact package and current owner-reported status before editing code.

No background polling, automatic synchronization of old conversations, or scheduled repository maintenance is configured.
