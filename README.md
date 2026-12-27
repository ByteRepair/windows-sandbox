# windows-sandbox

Windows builds of Microsoft's [MXC](https://github.com/microsoft/mxc) executor
`wxc-exec.exe` with its telemetry routing removed, published as releases for
Entoli's Windows build.

MXC is MIT licensed. Its build script reads routing metadata from a signed
telemetry DLL committed to the source tree and compiles it into the binary,
and the published binaries and SDK packages carry the same routing. A build
without that DLL is unrouted. This repo holds only the workflow that rebuilds
it, checks the result, and publishes it. It is not a fork: the source is
checked out at the upstream tag on every run.

## How it runs

`Build` polls `microsoft/mxc`'s latest release every six hours (and on
`workflow_dispatch`), skips a tag this repo already published, checks out the
tag, deletes `src/mxc-sdk/resources/telemetry-component/`, builds
`wxc-exec.exe` for x64, asserts the generated provider definition has
`IS_UTC_ROUTED: bool = false` and no group, smoke-tests `--help`, and publishes
a release tagged like upstream (`v1.3.0`) carrying `wxc-exec-x64.exe`, the
upstream license, `SHA256SUMS`, and a build provenance attestation.

## Consuming it

Entoli's Windows build downloads `wxc-exec-x64.exe` from the latest release
via `tool/windows/fetch-sandbox.ps1`; see `windows/AGENTS.md` in Entoli.

## License

The workflow here is MIT, see `LICENSE`. The binaries are built from
microsoft/mxc, MIT, Copyright (c) Microsoft Corporation; each release carries
upstream's `LICENSE.md` as `LICENSE.mxc.md`. Not affiliated with or endorsed by
Microsoft.
