# Testing

How this repository tests its adapters, fixtures and scripts. What each image
can do is in [docs/CAPABILITIES.md](docs/CAPABILITIES.md), generated from
`fixtures/capabilities.json`; the contract the tests check is
[docs/CONTAINER_CONTRACT.md](docs/CONTAINER_CONTRACT.md). When CI runs what is
in [CONTRIBUTING.md](CONTRIBUTING.md#when-ci-runs).

## What is tested

| Layer | Command | Needs Docker |
|---|---|---|
| Fixtures: syntax, cross-references, the newest release notes, the generated capability documents | `make validate-fixtures` | no |
| Pins in `versions.yaml` against the Dockerfiles and modules | `scripts/check-versions.py` | no |
| The Python scripts | `python3 -m unittest discover -q -s scripts -p 'test_*.py'` | no |
| Shell scripts | `make lint` | only without a local shellcheck |
| The dscsystems adapter: unit tests with the race detector, golangci-lint, govulncheck | `make go-test go-lint go-vuln` | no |
| The cbsigma adapter: unit tests with the race detector | `cd adapters/cbsigma && go test -race -count=1 ./...` | no |
| Every binary and fixture is in its image | `make verify-binaries verify-fixtures` | yes |
| Contract smoke test of each image: commands, fixtures, ready events, same-stack clients, T-selectors | `make smoke` | yes |
| Cross-stack self-test: the first of `ADAPTERS` against the others, and GOOSE and SV between every pair | `make interop` | yes |

`make ci` runs what CI runs, but for the unit tests of the scripts and of the
Go adapters. `ADAPTERS=<stack>` limits the smoke test to one image.

## What the results mean

- The cross-stack test compares independent stacks with each other. It shows
  that the harness and its pinned references agree; it is no evidence for a
  library under test, whose own suite runs against the published images.
- Nothing here is a certification or a conformance test of an upstream stack.
- A command a stack cannot provide answers the contract's unsupported event
  (exit 4) and is recorded as such, never as a pass.
- `scripts/write-results.py` writes the machine-readable results to
  `reports/`.

## Rules the tests follow

- Upstreams and base images are pinned, so that a run can be repeated.
  `upstream.yml` compares the pins with the latest upstream every day and
  builds and smoke-tests a candidate for a pin that is behind.
- A test waits for the contract's ready event before it uses a server or
  subscriber. The GOOSE and SV cross-checks also wait fixed times, where
  the timing itself is tested (retransmission, timeAllowedToLive).
- A failure on `main` gets a root cause before it is run again.

## Not covered

- The libiec61850 and iec61850bean adapters have no unit tests, and CI does
  not run those of the iec61850-rust adapter (`cargo test` in
  `adapters/iec61850-rust`): the smoke and cross-stack tests cover the three.
- The release workflow publishes without another smoke test; the released
  commit was tested on its pull request.
- OT Fabric's own stack (`own/go-iec61850/`) is tested by its own manual
  workflow and is not a reference here
  ([own/go-iec61850/README.md](own/go-iec61850/README.md)).
