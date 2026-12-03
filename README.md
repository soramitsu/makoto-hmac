# HMAC-SHA-256

Add the local `hmac` package to a consumer's Kamotsu dependencies. It imports
the Makoto `sha2` package. Use `authenticate` for a complete message or
`new`, `update` and `finalize` for a stream. Finalization preserves the
prefix. `verify` accepts exactly 32 bytes and compares all tag bytes. Keep keys
and padded messages within SHA-256's length domain of fewer than 2⁶⁴ bits.

From the package directory, run
`kamotsu test --native` for the
[RFC 4231 vectors](https://www.rfc-editor.org/rfc/rfc4231.html#section-4)
and rejection checks. The [HKDF comparison](https://github.com/soramitsu/makoto-hkdf) also checks
HMAC against the locked Rust implementation using public inputs.

The checked builds exercise functional behavior. Timing behavior of compiled
code, erasure of key material, and release proof obligations remain unqualified.

## Use with Kamotsu

This [Makoto](https://github.com/soramitsu/makoto) source library uses the package name `hmac`. With a matching Kamotsu toolchain on your path, run these commands from a directory for sibling checkouts.

```sh
git clone https://github.com/soramitsu/makoto-sha2.git sha2
git clone https://github.com/soramitsu/makoto-hmac.git hmac
kamotsu --package hmac check
kamotsu --package hmac test
```

A sibling application can import the package from its `Kamotsu.toml`.

```toml
[dependencies]
hmac = { path = "../hmac" }
```

## License

[Apache License 2.0](LICENSE).
