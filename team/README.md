# Team Melty workspaces

Each named folder preserves one component or coordination responsibility.

Component workspaces use:

- source/ — maintained source, with its matching build and dependencies documented.
- disks/ — disk images and original packages, identified by version and provenance.
- experiments/ — explicitly labeled work in progress.
- tested/ — preserved checkpoints accompanied by the exact test environment and results.

Coco and Ramona have coordination and review workspaces. A role README is the starting point for its work.

The current subfolders contain placeholders. No application source or disk image has been imported. A tested/ directory does not mean a tested build exists.

Use branches for isolated development and GitHub forks when a separate repository is intentionally needed. Avoid copying an entire evolving project into multiple team folders. Place a shared maintained routine under shared/ only after its interface and consumers are identified.
