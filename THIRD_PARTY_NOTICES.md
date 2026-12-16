# Third-Party Notices

## BTC Miner package

`artifacts/btcminer-sv2_0.1.1-7_arm64.deb` is based on the ARM64 package recovered from the inspected Raspberry Pi container image. Its embedded `/usr/share/doc/btcminer-sv2/copyright` declares the MIT License and Copyright (c) 2026 VirtusVerbis. Project reference: [VirtusVerbis/BTC_Anrdoid_Miner](https://github.com/VirtusVerbis/BTC_Anrdoid_Miner).

The package's documentation examples, UI placeholder, and maintainer contact were sanitized. The miner executables and remaining package payload are unchanged. SHA-256 of `usr/bin/btcminer-sv2`: `c62f0b7ed8d2b587e9cdf76e7a869b2e2f54e0b6622ee92299978a4e1e52d74a`. The package's embedded copyright notice remains in the artifact and is not replaced by this repository's root `LICENSE`.

## Base image and dependencies

The Debian base image and installed system packages retain their respective upstream licenses and notices. Consult Debian package metadata and upstream project notices for those components.
