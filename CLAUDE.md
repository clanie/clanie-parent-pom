# CLAUDE.md

Guidance for Claude Code (claude.ai/code) and every other coding agent working in this repository.
`AGENTS.md` and `.github/copilot-instructions.md` point here; do not keep a second copy of the rules
in them.

**The rules of the workspace also apply here.** This repository is normally checked out as
`parent-pom/` inside a workspace whose root holds an umbrella `CLAUDE.md` (the `clanie-workspace`
repository) with the rules every project shares. Read that file too when it is there. This file
holds only what is particular to this library.

**This is a public repository, used by more than one application.** Nothing private goes in it,
this file included: no secrets, no hostnames, nothing about an application that uses it.

## Changing and releasing

- This is its own Git repository. Inside the workspace, `cd` into it before any git operation.
- Code moves into a library on its second real use, never speculatively, and as a pure move plus an
  import change in the application, committed and deployed on its own.
- After a change: bump the version in `pom.xml`, update the reference in the consumer's `pom.xml` or
  in the parent POM, and run `./mvnw clean install` here before building the consumer.

## Project Overview
The parent POM of the Clanie Java projects: shared Maven configuration, plugin setup and dependency
management. Every library and application inherits from it.

## Working here
- A version changed here changes it for every consumer. Build one consumer against the change
  before publishing it.
- Every Java file in the libraries starts with the GPL copyright and licence notice; the header
  text is in each library's `CLAUDE.md`.

## Security Guidelines
- Never commit sensitive credentials
