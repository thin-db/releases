<div align="center">
  <img src="assets/thindb-mark.svg" width="82" height="82" alt="thinDB" />
  <h1>thinDB releases</h1>
  <p>Columnar SQL analytics on a single machine.</p>
  <p><a href="CHANGELOG.md">Release notes</a> · <a href="PLATFORMS.md">Platforms</a> · <a href="VERIFY.md">Verify a download</a></p>
</div>

> **Technical preview.** 0.2.0-rc.16 is a release candidate for 0.2.0. Try it on a separate copy of your data and keep your original sources.

thinDB is free to use, including in production, under the [thinDB Binary License 1.0](LICENSE). By installing or running it, you agree to its terms. Tests and benchmarks need no acceptance step. You need a separate agreement to sell a managed database service, or for production use or commercial distribution by a group with revenue of US$1 billion or more. Write to licensing@thindb.com.

## Download 0.2.0-rc.16

| System | Standard server | Optional build tools |
| --- | --- | --- |
| Linux Intel / AMD | [Server](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-linux-x86_64.tar.gz) | [Zig + SDK](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-tools-0.2.0-rc.16-linux-x86_64.tar.gz) |
| Linux ARM64 | [Server](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-linux-aarch64.tar.gz) | [Zig + SDK](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-tools-0.2.0-rc.16-linux-aarch64.tar.gz) |
| macOS Apple silicon | [Server](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-macos-aarch64.tar.gz) | [Zig + SDK](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-tools-0.2.0-rc.16-macos-aarch64.tar.gz) |
| macOS Intel | [Server](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-macos-x86_64.tar.gz) | [Zig + SDK](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-tools-0.2.0-rc.16-macos-x86_64.tar.gz) |
| Windows Intel / AMD | [Server](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-windows-x86_64.zip) | [Zig + SDK](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-tools-0.2.0-rc.16-windows-x86_64.zip) |
| Windows ARM64 | [Server](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-windows-aarch64.zip) | [Zig + SDK](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-tools-0.2.0-rc.16-windows-aarch64.zip) |

[All CPU variants](PLATFORMS.md) · [Release notes](previews/0.2/0.2.0-rc.16.md) · [Checksums](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/SHA256SUMS) · [Manifest](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/manifest.json) · [Verification](VERIFY.md)

thinDB is an analytics database for large tables, joins and aggregations. Connect to the standalone server using a MySQL or experimental PostgreSQL client, or use the thinDB native protocol.

## Choose a release

| Channel | Use it for | What to expect |
| --- | --- | --- |
| [**Stable**](releases/README.md) | Everyday use within a supported release line | A tested version with a complete set of supported downloads and upgrade notes. |
| [**Release candidate**](previews/README.md) | Evaluating an upcoming release | A specific preview with known limitations and a list of changes to try. |
| [**Nightly**](nightlies/README.md) | Trying recent changes on a separate copy of your data | A dated experimental build. Some days may have no new build. |

A patch updates one release line. You can stay on that line when a new minor version arrives. Nightlies and candidates have separate download links.

## Choose a build

Start with the [platform guide](PLATFORMS.md). If you are unsure which processor features your machine supports, choose the standard build for your OS and architecture.

Each release has a versioned manifest, checksums and release notes. For a benchmark or repeatable deployment, keep the exact version, archive name and checksum together.

## What's in the archives?

The server runs SQL without a compiler. For native source functions, download the matching tools for the same operating system, CPU architecture and version. Extract them beside the server so that `zig/` and `thindb-sdk/` are siblings of the executable. Keep the tools installed for restarts. Only run trusted code.

This repository is for version information and server downloads. The automatic source archives on a release page contain the release metadata. Choose a named server package to install thinDB.
