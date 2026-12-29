# Choose a ThinDB 0.2.0-rc.16 build

[The current preview](README.md) includes 13 server packages and six optional toolchains. Use the tools for the server's operating system and architecture across all CPU variants in that row.

| Operating system | Processor | Standard package | CPU-specific packages |
| --- | --- | --- | --- |
| Linux | Intel or AMD 64-bit | [`linux-x86_64`](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-linux-x86_64.tar.gz) | [`linux-x86_64-v3`](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-linux-x86_64-v3.tar.gz), [`linux-x86_64-v4`](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-linux-x86_64-v4.tar.gz) |
| Linux | ARM64 | [`linux-aarch64`](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-linux-aarch64.tar.gz) | [`linux-aarch64-graviton3`](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-linux-aarch64-graviton3.tar.gz), [`linux-aarch64-graviton4`](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-linux-aarch64-graviton4.tar.gz) |
| Windows | Intel or AMD 64-bit | [`windows-x86_64`](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-windows-x86_64.zip) | [`windows-x86_64-v3`](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-windows-x86_64-v3.zip), [`windows-x86_64-v4`](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-windows-x86_64-v4.zip) |
| Windows | ARM64 | [`windows-aarch64`](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-windows-aarch64.zip) | — |
| macOS | Intel | [`macos-x86_64`](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-macos-x86_64.tar.gz) | [`macos-x86_64-v3`](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-macos-x86_64-v3.tar.gz) |
| macOS | Apple silicon | [`macos-aarch64`](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.16/thindb-0.2.0-rc.16-macos-aarch64.tar.gz) | — |

## Choosing a CPU variant

Start with the standard package if you are unsure about your CPU, or if the same download must run on a mixed fleet. Every server package is built for speed. A CPU-specific package can use additional instructions and may fail to start on older processors.

- **Intel and AMD.** The [x86-64-v3 and x86-64-v4 levels](https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html) specify complete feature sets. A v3 build requires AVX2 plus the other v3 features. A v4 build requires the v4 AVX-512 subsets in addition to v3. Check the features exposed to the guest when running in a VM. On v4 hardware, compare v3 and v4 under your usual workload before standardizing on one.
- **Linux ARM64.** Use the Graviton3 or Graviton4 package on its matching processor. Choose the standard ARM64 build for other processors unless the release explicitly identifies a compatible variant.
- **Apple silicon and Windows ARM64.** Choose the native ARM64 build for the operating system.

## What to download

The archive name includes the version and package name. Windows packages use ZIP. Linux and macOS packages use gzip-compressed tar archives. Each package includes the server, instructions, license and notices. Regular SQL runs without a compiler. The tools for compiling Zig functions from source are separate.

[Verify a download](VERIFY.md) · [Back to downloads](README.md)
