# 🧵 threadsclaw

Threads saved scraper. Pulls your Threads saves into agent-friendly archives.

> [!NOTE]
> This repository is an early concept. It contains no scraper code, command,
> or archive format yet, so there is nothing to run. Sections below record what
> is open rather than what is implemented.

## Install

Nothing to install. The repository has no code, `package.json`, or release.

## Quick start

There is no command to run yet. No command, browser flow, or authentication
method has been chosen.

## Why

Saved Threads posts are hard for an agent to use where they sit. The concept is
to turn them into an archive an agent can read.

## Usage

Not implemented. Open choices, recorded in [`.agents/design.md`](.agents/design.md):

- Source account or session state
- Saved-item capture operation
- Progress and error reporting
- Archive output and file layout
- Source metadata preservation

## How it works

Not implemented. The intended flow is saved Threads items in, archive out.
Authentication, storage, file names, and schemas remain open. No claim is made
that an archive will be complete, current, or private.

Naming and voice rules are in [`.agents/brand.md`](.agents/brand.md).

## Contributing

Contribution guidelines are inherited from
[pooriaarab/.github](https://github.com/pooriaarab/.github). Open an issue
before proposing a design, since the scraper mechanism is still undecided.

## License

[MIT](LICENSE). ThreadsClaw is not an official Threads or Meta product.
