# CoCoDesk project instructions

This repository is part of the wider COCODESK project. It uses project instructions, component responsibilities, source files, and recorded evidence to coordinate Team Melty.

## Begin each work session

Read PROJECT_STATE.md, the relevant team README, and the latest applicable session and test records. Identify the exact input files, build/version, source commit, component owner, protected checkpoint, and intended change. Do not treat an older headquarters report as the current state of an uninspected build.

## Preserve the work

- Preserve original imported source packages and disk images byte for byte. Record filenames, provenance, and SHA-256 hashes.
- Keep a protected checkpoint intact. Make changes in an explicitly named successor and, once code development begins, a focused development branch.
- Keep working source, disk images, experiments, and tested checkpoints distinguishable.
- Document shared routine interfaces and consumers before changing them.
- An empty folder, a filename, or successful compilation does not establish runtime acceptance.
- Do not upload credentials, personal documents, or unrelated files as part of a source import.

## CoCoDesk engineering

Preserve the independent-application architecture and the established CoCoDesk interface. The integration goal is CoCoDesk → application → CoCoDesk. Inspect the actual shell and application before assuming a loader filename, drive assignment, memory range, graphics mode, or return procedure. Never indiscriminately clear all 64K.

Use the historical headquarters decisions in docs/BUILD_REGISTER.md as import and review leads. Reconcile them with exact source files and newer owner reports before changing component behavior.

## Evidence and handoff

Record host inspection, accelerated XRoar, normal-speed XRoar, and physical CoCo 2 with CoCoSDC separately. Name the build, environment, actions, expected result, observed result, and evidence source. Distinguish owner-reported results from tests executed in the current session.

At the end of meaningful work, update PROJECT_STATE.md and docs/SESSION_LOG.md with changed files, actual tests, unresolved issues, and the next action. Add build and test records when applicable. State explicitly when runtime tests were not run.

Team names identify responsibilities. They do not imply continuously running workers, synchronized historical chats, or background maintenance.
