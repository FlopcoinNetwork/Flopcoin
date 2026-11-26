# Flopcoin Network release signing key

| Field | Value |
|---|---|
| User ID | Flopcoin Network Release Signing (official release key) <team@flopcoin.net> |
| Type | EdDSA / ed25519 (sign, certify) |
| Fingerprint | `7CC2 71F5 1753 FFA9 DCA6  FB77 75C9 E4D9 74FD 659F` |
| Created | 2026-11-26 |
| Expires | 2029-11-26 |

Import and verify:

```sh
gpg --import contrib/gpg/flopcoin-release-key.asc
gpg --fingerprint team@flopcoin.net
gpg --verify contrib/gpg/SHA256SUMS-depends.asc contrib/gpg/SHA256SUMS-depends
```

The fingerprint above must also match the one published at https://flopcoin.net.
The private key is held offline by the project owner; never trust a different key.

`SHA256SUMS-depends` lists reference hashes of candidate dependency tarballs
(OpenSSL 1.1.1w and miniupnpc 2.1.20190625 / 2.2.8) that were downloaded from the upstream
projects on 2026-11-27. Only miniupnpc 2.1.20190625 is wired into `depends/` in v2.0.1.0.