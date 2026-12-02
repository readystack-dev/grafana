# Provenance — Grafana (`v13.3.2-CE-ubuntu24.04-r3`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/grafana/grafana
- Revision built: `v13.3.2` (commit `b8e90ef2a99c8629339e7233a7a813456d87c075`)
- Source tree: `3e6c702252fbe186e2ab44257253f953655d8b5a06281005c27c5c9a47cd5295` over 24136 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796190702` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/grafana:v13.3.2-CE-ubuntu24.04-r3` — index digest `sha256:9561ff48f0146c39efac1d27b6f14bb426bbc391c4aebcd83677c82a8d1ba2b6` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:9867d6e7194710b6065f683e49fa4c4f3f505c70f75ae2ee6c98d5dbe2b5ce1e` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/grafana:v13.3.2-CE-ubuntu24.04-r3`

## Pinned inputs, and why

- 43 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, language runtimes and toolchains 1, dependency versions readystack sets 13, pins in the kit's dockerfiles 15, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-grafana-v13.3.2-CE-ubuntu24.04-r3.trail.json`, published beside this archive and signed with the release key (`ReadyStack-grafana-v13.3.2-CE-ubuntu24.04-r3.trail.json.sigstore`), and readable at https://readystack.dev/products/grafana/trail/v13.3.2-CE-ubuntu24.04-r3.

