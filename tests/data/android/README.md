# Real attestation chains

The other Android tests build their certificates in code. These are chains from real keystores, to make sure the station's checks accept what phones actually send and not only what our own test factory makes.

Each `.pem` file is one chain, leaf first, root last. They come from the test resources of [google/android-key-attestation](https://github.com/google/android-key-attestation) (`src/test/resources/pem`), under the Apache License 2.0 in `LICENSE.android-key-attestation`. Only the file layout was changed: the four certificates of each chain were joined into one file.

| File | Key | Level | Notes |
|---|---|---|---|
| `ec-tee.pem` | EC | TEE | ends in Google's RSA root |
| `rsa-tee.pem` | RSA | TEE | ends in Google's RSA root |
| `rsa-strongbox.pem` | RSA | StrongBox | valid path, but its root isn't one of Google's published roots |
| `ec-strongbox.pem` | EC | StrongBox | broken: the leaf isn't signed by the next certificate, so path validation has to reject it |

Every leaf attests the challenge `abc`. We don't have the private keys, so a record built from these can't carry a valid signature: the tests check the chain, the attestation and the root, and expect the signature check to fail.

`google-roots.pem` is the list published at https://android.googleapis.com/attestation/root, fetched on 2026-12-13. It holds the older RSA root (serial `f92009e853b6b045`) and the newer `Key Attestation CA1` root.
