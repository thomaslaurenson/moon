# moon

![Release Build](https://img.shields.io/github/actions/workflow/status/thomaslaurenson/moon/tag.yml?style=flat&label=release&logo=github) ![Main Build](https://img.shields.io/github/actions/workflow/status/thomaslaurenson/moon/main.yml?style=flat&label=main&logo=github)

![Release Version](https://img.shields.io/github/v/release/thomaslaurenson/moon?style=flat&logo=github) ![Release downloads](https://img.shields.io/github/downloads/thomaslaurenson/moon/total?style=flat&label=downloads&logo=github)

![Go Version](https://img.shields.io/github/go-mod/go-version/thomaslaurenson/moon?style=flat&logo=go) ![Code Coverage](https://img.shields.io/badge/Coverage-91.1%25-blue?style=flat&logo=go)

To the moon! A self-contained binary that composes AI agent instructions from markdown fragments, embedded at build time so it needs no files at runtime

## Overview

Agent instruction files such as `CLAUDE.md` are usually copied from one repository to the next, and each copy drifts as the rules change. moon keeps each rule in one markdown file, called a fragment, and names the set of fragments a kind of project needs, called a bundle. One command writes a bundle into a repository, so after a rule changes, running it again brings that repository up to date.

moon is released for Linux, macOS and Windows. It writes `CLAUDE.md` for Claude Code, `AGENTS.md` for agents that read that file, and instruction files for GitHub Copilot. It writes whole files, and does not merge its rules into instructions written by hand.

## Installation

moon is a single binary, with every fragment and bundle built into it. Download one from the [releases page](https://github.com/thomaslaurenson/moon/releases), or use the installer script:

```sh
curl -fsSL https://github.com/thomaslaurenson/moon/releases/latest/download/install.sh | bash
```

On Windows, use the PowerShell installer script:

```powershell
irm https://github.com/thomaslaurenson/moon/releases/latest/download/install.ps1 | iex
```

You can also install with Go:

```sh
go install github.com/thomaslaurenson/moon@latest
```

To build from a clone, which needs the Go version named in `go.mod`, run `make build`. It writes the binary to `dist/moon`.

## Usage

### Find a bundle

Use this to pick the bundle for the kind of project you are working on. Each line is a bundle and what it is for:

```console
$ moon bundle list --long | grep '^go-'
go-cli               Go CLI application - full project (code + testing + scaffolding + release + CI).
go-cli-code          Go - code-authoring rules. Point an agent here when writing or reviewing Go code.
```

### Write a bundle into a repository

Run this from inside the repository. The first argument names the tool that reads the file:

```console
$ moon init claude go-cli
[+] wrote /home/jdoe/repos/myapp/CLAUDE.md
[*] initialised /home/jdoe/repos/myapp (1 file(s)) for target claude
```

For Claude Code, use `claude`. For agents that read `AGENTS.md`, use `agents`. For GitHub Copilot, use `copilot`, which writes `.github/instructions/<bundle>.instructions.md`.

Name more than one bundle to combine them. `claude` and `agents` write them into one file, and `copilot` writes one file for each bundle. moon stops rather than overwrite a file that exists, so add `--force` to replace it after a rule changes.

### Other tasks

```sh
# See what init would write, without writing it
moon init claude go-cli --dry-run

# List the fragments a bundle expands to, in order
moon bundle expand go-cli

# Print an assembled bundle, or a single fragment
moon bundle show go-cli
moon fragment show golang/errors

# List the fragments whose names match a filter
moon fragment list golang

# List bundles or fragments as JSON, for a script
moon bundle list --json

# Check every bundle for missing fragments, include cycles and orphans
moon check
```

Run `moon --help` for every command and flag.

## Development

moon needs the Go version named in `go.mod`. Fragments live in `src/fragments` and bundles in `src/bundles`, and `make build` embeds them into `dist/moon`. `make help` lists every target. Before you push, run everything CI runs:

```sh
make ci
```

`make ci` runs `moon check` against the fragments in the clone, so a bundle that names a missing fragment fails it.
