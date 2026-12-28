# Verify a download

Each release includes SHA-256 checksums. The packages and checksum file are unsigned. Checksums let you detect incomplete or mismatched downloads. Obtain the expected digest through a trusted channel to verify provenance.

1. Choose a version and the server for your operating system and CPU. If you also want to compile functions, download the corresponding tools package.
2. Save the checksums from the release you downloaded. For the current preview, use [RC13 SHA256SUMS](https://github.com/thin-db/releases/releases/download/v0.2.0-rc.13/SHA256SUMS).
3. For each file, replace the example filename in the appropriate command below. Compare the complete digest with the entry for that exact filename before you extract it. Stop if any value differs.

### Linux

```sh
sha256sum ./archive.tar.gz
```

### macOS

```sh
shasum -a 256 ./archive.tar.gz
```

### Windows PowerShell

```powershell
Get-FileHash -LiteralPath .\archive.zip -Algorithm SHA256
```

[Back to downloads](README.md)
