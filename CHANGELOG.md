# Changelog

Every merge into `main` is a release with its own version. From 0.3.0 on this file has one
heading per version, newest first, written by the release bot from the pull request. The
changes before that are in one list, below the newer versions.

## [0.6.0] - 2027-01-01

- New: a client can trust the servers of a cluster by the cluster's public key.

## [0.5.1] - 2027-01-01

- The security policy says that version 0 is strictly for non-production use, and that all our
  software is used at your own risk and has no warranty.
- The security policy no longer promises a time for an answer or a fix for version 0.

## [0.5.0] - 2026-11-21

- New: the node list carries each node's id and public keys.

## [0.4.2] - 2026-11-19

- Internal: a dependency is updated. Nothing changes for users.

## [0.4.1] - 2026-11-19

- Internal: recorded exchanges prove that released clients keep working with newer servers.

## [0.4.0] - 2026-11-19

- New package api: the HTTP API handler of the server, with the share, login and node list
  interfaces it uses.
- New package remote: the client of one server node, including the version check.
- New package apitest: runs the real API handler over loopback TCP with in-memory shares, logins and
  node lists, for tests of servers and clients.

## [0.3.5] - 2026-11-14

- Internal: contributors are told to merge `main` down to fix a branch the bot cannot rebuild.
  Nothing changes for users.

## [0.3.4] - 2026-11-14

- Internal: a release of common no longer opens a pull request in the server. Whoever changes common
  updates the server and the client by hand. Nothing changes for users.

## [0.3.3] - 2026-11-14

- Internal: a failed release, merge or scheduled check opens an issue that emails the owner. Nothing
  changes for users.

## [0.3.2] - 2026-11-14

- The protocol names the server and client version headers and the digests a block request carries.

## [0.3.1] - 2026-11-14

- Internal: a release of the shared code now opens the pull request that moves the server to it, and
  the server's release does the same for the client.

## [0.3.0] - 2026-11-14

- The protocol names a second digest of a file, the tail digest: the SHA-256 of its last 64 KiB,
  sent in the header `X-SpliceFS-Tail-Digest`.

## [0.1.1 to 0.2.3]

### Added

- `units`: fuzz tests for the size and duration parsing, and `make fuzz` to run them.
- Trunk development: one branch, `main`, and one version per change.

## [0.1.0] - 2026-11-11

### Added

- `wire`: the JSON bodies and header names of the HTTP API, version 1.
- `units`: the size and duration types used in the configuration files.
- Code quality checks at their strictest: every linter is on, and each one that is off says
  why in `.golangci.yml`. `units` now declares its errors (`ErrNoNumber`, `ErrNoUnit`,
  `ErrUnknownUnit`, `ErrNotWhole`, `ErrTooLarge`), so callers can test for them.
- `make lint` also runs ShellCheck, with every optional check on, and `make check` fails when a
  compiled program or a file over 1 MiB is tracked.
- `make check` fails when a tracked file names a private machine, account or place, and the
  ignore rules cover programs built in place, editor leftovers and disk images.
