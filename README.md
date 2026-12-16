# BTC Miner Raspberry Pi Container

Reproducible single-container packaging for the experimental Stratum V2 CPU miner, reconstructed from the first running ARM64 Docker container inspected on one of our Raspberry Pi hosts.

The source image was `btcminer-sv2:0.1.1-7-arm64` (`linux/arm64`). This repository keeps the application/package and deployment recipe, not the live instance: no container volume, pool/worker settings, container or host addresses, network/VLAN configuration, logs, or full image archive are included.

## Related deployments

- [BTC Miner x86_64 Container](https://github.com/svensons001/BTCMiner-x86_64-Container) — single-service Docker deployment for amd64.
- [Shield BTC Miner Container](https://github.com/svensons001/Shield-BTC-Miner-Container) — ARM64 Docker deployment for the NVIDIA SHIELD TV.
- [Proxmox BTC Miner LXC Helper](https://github.com/svensons001/proxmox-btcminer-helper) — native Ubuntu LXC alternative; it does not install Docker.

## Included

- ARM64 Debian package `artifacts/btcminer-sv2_0.1.1-7_arm64.deb`
- Dockerfile and single-service Compose deployment
- Entrypoint, dashboard page, and LAN telemetry/control bridge
- Scoped MIT license for the original deployment and dashboard files
- Separate third-party attribution for the miner package

The Debian package was extracted from the ARM64 image. Its non-executable documentation examples, UI default placeholder, and maintainer contact were sanitized before bundling. Miner executables and the remaining package payload are unchanged. The packaged miner's SHA-256 is `c62f0b7ed8d2b587e9cdf76e7a869b2e2f54e0b6622ee92299978a4e1e52d74a`; the sanitized Debian artifact's SHA-256 is:

```text
2714c5435b498123cc5deb14c1cb16f2dc30fe5c499555f93a695d3ff303abb3
```

## Requirements

- Docker Engine and Docker Compose on Linux ARM64
- An existing Docker network with IPAM that provides the layer-2 mining path
- A reserved, unused container IP on that network
- A reachable Stratum V2/JDC endpoint and a unique worker identity

This repository does not create the host's network/VLAN, copy any live settings volume, or publish the dashboard port on the Docker host. Configure an existing network and the required values in your own `.env`.

## Configure and run

1. Copy `.env.example` to `.env`.
2. Set the existing network name, an unused container IP, your JDC endpoint, a unique worker, and only the trusted dashboard client CIDRs.
3. Review the resolved configuration. Mining autostart defaults to `false`.
4. Start only after validating the network and settings:

```sh
docker compose config
docker compose up -d --build
docker compose ps
```

The dashboard listens on container port 8088. It is not published on the Docker host. The bridge has no password authentication; allow only trusted client CIDRs and do not forward this port to the Internet.

## CPU limit observed on the Raspberry Pi

All 75 running BTC miner containers inspected on the Raspberry Pi host have Docker `NanoCpus=25000000`. That is a hard ceiling of `0.025` CPU, or **2.5% of one logical CPU core per container** (25 ms of CPU time per 1-second period). It is a maximum, not a reserved share.

This repository's Compose example does not currently apply that limit automatically. To reproduce it for this service, add `cpus: 0.025` under `services.miner` before deployment.

## Persistent data and privacy

The named `miner-data` volume stores endpoint, worker, and autostart settings. Keep it local and never commit or copy it into a repository. The example dashboard address uses the documentation-only `192.0.2.1`; replace it with your own endpoint in the UI.

No credentials, live environment values, private addresses, runtime settings, logs, or mining history are included.

## License

The root [MIT license](LICENSE) applies only to original deployment and dashboard files authored for this project by Sven Hotzkow, to the extent those rights are held by him. It does not relicense the included miner package or other third-party files. The package's embedded MIT notice identifies its own copyright holder; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).