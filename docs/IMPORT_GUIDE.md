# Import existing CoCoDesk work

Import one exact component package at a time.

1. Identify the component, version, package origin, and whether the owner considers it a protected checkpoint or an experiment.
2. Preserve the original archive or disk image without conversion. Keep the original filename within a version-specific directory under the component's disks/ or tested/ area as appropriate.
3. Calculate and record SHA-256 hashes for the original package and relevant extracted files. Record the original name, repository path, origin, import date, and matching source/build identity.
4. Inspect the contents. Keep source under source/ and identify its assembler/interpreter, build procedure, dependencies, and matching disk image. Preserve the original package even when extracting working copies.
5. Add a row to BUILD_REGISTER.md. Mark unknown source-to-binary relationships as unknown.
6. Record historical tests with their source and environment. Use tested/ only for checkpoints with a named test record; an owner-reported pass can be recorded as such.
7. Commit the import with a descriptive message, update PROJECT_STATE.md and SESSION_LOG.md, and then choose a separate experiment or development branch.

Do not rebuild, rename internal disk files, normalize source line endings, or overwrite a working checkpoint merely to organize the import. Source files from retro systems may use significant byte encodings or line endings.

## Import record

- Component:
- Original package and version:
- Source/provenance:
- Protected or experimental standing:
- Import date:
- Original filename → repository path:
- SHA-256:
- Source-to-binary match:
- Build procedure and dependencies:
- Known tests, environment, date, and reporter:
- Unknowns and next action:

## Public repository scope

Import project code and deliberately selected test fixtures. Review app data before adding it; real personal notes, appointments, credentials, and unrelated files do not belong in a routine source import.
