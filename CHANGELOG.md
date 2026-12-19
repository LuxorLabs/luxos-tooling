# LUXOS TOOLING CHANGELOG

- [LUXOS TOOLING CHANGELOG](#luxos-tooling-changelog)
  - [\[Unreleased\]](#unreleased)
  - [\[0.0.2\]](#0.0.2)

<!--
All notable changes to this project will be documented in this file.
Please, use the format:

## [Unreleased]

 - <module>: short description

-->
## [Unreleased]

 - ci: fix daily workflow, update sq token
 - luxos: requires Python 3.11 or later
 - ci: install CI tools from hash-pinned lock files; build release files in their own job
 - ci: test on Python 3.11 to 3.13
 - ci: run the Ubuntu jobs on ubuntu-latest
 - ci: add Renovate to keep the CI tool locks up to date
 - ci: add a ci-ok job that passes only when every pull request job passes, for the ruleset to require
 - ci: a v* tag runs only tag.yml, so it no longer also publishes a beta; tag.yml creates the GitHub release with the final files
 - docs: add a security policy (SECURITY.md)

## [0.2.5]

- added new commands to api.json

## [0.2.4]

- adds --version flag to luxos.cli scripts
- luxos is a namespaced project
- version information is now from luxos.version module

## [0.2.2]

- major documentation refactor
- better flags handling


## [0.1.0]

- cli: added many new flags, including --range and --db


## [0.0.9]

- asyncops: standardize module level variables TIMEOUT/RETRIES/RETRIES_DELAY
- asyncops: re-raise timeouts with the correct exception MinerCommandTimeoutError
- cli: handle flags for rexec (TIMEOUT/RETRIES/RETRIES_DELAY)
- cli: new log format
- cli: better support for exceptions captured in cli.cli
- utils: launch uses a base LuxosLaunchError for all exceptions


## [0.0.8]

- added a new cli.flags module to handle range flags (eg. allowing 127.0.0.1-127.0.0.9 ranges)
- add luxos.utils.ip_ranges to list ip addresses from a text
- remove *pyz files
- update pyproject.toml with latest ruff settings and pplied ruff to the codebase


## [0.0.7]

- add to the cli.cli decorated function an 'attributes' attribute


## [0.0.6]

- support for misc.launch batched uperations
- fix timing report issue hor-1155

## [0.0.5]

- new cli support for epilog/description
- add new iter_ip_ranges function

## [0.0.2]

- beta-builder: automatically publish beta packages into pypi from main branch
- improve debug logging
- adds a new luxos.cli package
