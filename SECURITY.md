# Security policy

## Reporting a vulnerability

**Do not report security vulnerabilities through public issues, discussions or pull requests.** A public report tells an attacker about the hole before a fix exists.

Use [GitHub's private vulnerability reporting](https://github.com/LuxorLabs/luxos-tooling/security/advisories/new) instead. It opens a private thread with the maintainers of this repository.

Tell us what you found, how to reproduce it, and what an attacker gets out of it. If we act on a report, we will coordinate the disclosure with you.

## What is in scope

This repository: the `luxos` Python package (the sync and async API clients in `src/luxos`, and the `luxos`, `luxos-run` and `health-checker` commands), the release files published to [PyPI](https://pypi.org/project/luxos/), and the CI workflows that build and publish them.

The LuxOS firmware itself, including the miner API this package talks to, is out of scope because it can't be fixed here, though we would still like to hear about it.

## What deserves a report

The tools act on miners for whoever runs them and hold what that takes, so the interesting failures are about where that reaches:

- A LuxOS session id, or the database password `health-checker` reads from its config, reaching somewhere it should not: a log line, an exception message, a file the tools write.
- A range file (`--range @file.csv` or `--range @file.yaml`) or a miner's response that makes the tools run code.
- A command reaching a miner other than the ones the caller listed.
- A `luxos` release on PyPI that this repository's workflows did not build. Releases they publish carry provenance on PyPI naming the workflow.

## What is not a vulnerability

- `luxos-run` running the Python script you give it. Running your code against your miners is what it is for.
- A miner doing what a command tells it to. The miner API's authentication and transport belong to LuxOS, not to this package.
- Code running when a file written by `luxos-run --pickle` is unpickled. Unpickling runs code, so only load output you produced.

## Supported versions

There are no long-term support branches. Whatever gets fixed goes out in the next release on PyPI, and nothing is backported.
