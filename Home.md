# Welcome to the meso-miner Wiki

Technical documentation for **meso-miner**, the hub-stripped community miner fork of the URNetwork provider, kept at full parity with the `urnetwork-3.23-fix` fork.

## 📖 Documentation

### Getting Started
* [Installation](Installation) — bare-metal install, post-install setup
* [Docker Deployment](Docker-Deployment) — images, env vars, update behavior
* [Multi-Container Scaling](Multi-Container-Scaling) — multiple containers per host
* [Adding Proxies](Adding-Proxies) — first proxy list and auth

### Configuration and Ops
* [Configuration Reference](Configuration) — complete env var reference and profiles
* [Bittensor Operations (Subnet 25)](Bittensor-Operations)
* [urnet-tools (Go)](urnet-tools-go) — the management CLI
* [Proxy Management](Proxy-Management) — add/remove, hot-reload, health, traffic
* [Proxy URL Sources](Proxy-URL-Sources) — live proxy feeds
* [High-Volume Performance Tuning](High-Volume-Performance-Tuning)
* [Node Identity](Node-Identity) — dashboard labels and identities

### Diagnostics and Reference
* [Troubleshooting](Troubleshooting)
* [Monitoring](Monitoring) — Prometheus metrics and the Grafana bundle
* [Log Message Reference](/full-bars/meso-miner/blob/main/LOG_REFERENCE.md)
* [Project Structure](Project-Structure)
* [Traffic Amplification](Traffic-Amplification)

> The standalone hub dashboard is **removed**. Fleet visibility is served by the Prometheus `/metrics` endpoint (`urnet-tools metrics on`) and the Grafana monitoring bundle.
