# WinDAV

A WebDAV client for Windows that mounts a remote share as a drive, through [WinFsp](https://winfsp.dev/). It speaks plain RFC 4918 and knows Nextcloud in particular.

The project is in early development. Listing and reading work, writing does not yet. What is planned, and in which order, is tracked in the [issues](https://github.com/ernolf/WinDAV/issues) and their milestones.

## Using WinDAV

- **[Scope](Scope)** — what WinDAV is, what it is deliberately not, the limits of the Windows WebClient it starts from, and the stages it is built in.
- **[Zielsetzung](Zielsetzung)** — the same document in German.

Installation, the command line, accounts and mounts get their pages once there is a release to install.

## Development

- **[Decisions](Decisions)** — every decision the code rests on, with the reason for it and what reversing it would cost. Written before the code, appended to and never renumbered.
- **[Entscheidungen](Entscheidungen)** — the same document in German. Where the two disagree, the English one is the one that counts.
- **[Repository Decisions](Repository-Decisions)** — the decisions about how the project is run: what the repository allows, what the automation does, what has to pass before a change reaches `main`.
- **[Repository-Entscheidungen](Repository-Entscheidungen)** — the same document in German.

The repository carries only what ships: source, tests, workflows, licences. What a person reads about the project lives here.
