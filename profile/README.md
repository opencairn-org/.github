<p align="center">
  <img alt="Cairn's logo: a dark mountain silhouette on a teal tile, a stack of stones marking the trail." src="https://raw.githubusercontent.com/opencairn-org/.github/main/profile/logo.svg" width="112" />
</p>

<p align="center">
<strong>Your training data. Your server.</strong><br />
Cairn is a free and open source, self-hosted activity tracker for Strava, Garmin and file imports.
</p>

<p align="center">
<a href="https://opencairn.org">Website</a> · <a href="https://docs.opencairn.org">Documentation</a> · <a href="https://github.com/opencairn-org/cairn-core/releases">Releases</a>
</p>

## What is Cairn? 🏔️

Cairn collects every workout you record, from every service you use, on a server you run. It imports from Strava and Garmin Connect, takes GPX, TCX and FIT uploads and manual entries, and recognises when several of them describe the same workout. Those sources are merged into one activity, field by field, under rules you set; edits you make by hand are never overwritten by a later import.

On top of that sit the analysis you would expect from a training platform: best-effort curves for power, heart rate, speed and pace, segments with leaderboards, training load (CTL, ATL, TSB), time in zones, and export back to GPX, TCX or FIT. A social layer with follows, kudos, clubs and moderation is built in, and ActivityPub federation is available for instances that want it.

The goals behind it:

- **Ownership.** No SaaS lock-in, no data sold, no tiers. Your history lives in your database and leaves it in open formats.
- **Many sources, one truth.** A ride recorded by your head unit and uploaded to two services is one activity, not three.
- **An open provider contract.** Providers are standalone workers that speak a small protobuf + NATS contract, published under Apache-2.0. A new platform never touches the core, and you can write one in Go or Python with the SDKs below.
- **Self-host first.** One distroless binary serves the API and the web UI. Deploy with Docker Compose or the included Kubernetes manifests.

## Repositories

| Repository | What it is |
|---|---|
| [cairn-core](https://github.com/opencairn-org/cairn-core) | The server and web UI: import pipeline, merge engine, analysis, accounts, social layer. Start here. |
| [cairn-provider-strava](https://github.com/opencairn-org/cairn-provider-strava) | Strava import worker (Go): activities, laps, segment efforts, gear. |
| [cairn-provider-garmin](https://github.com/opencairn-org/cairn-provider-garmin) | Garmin Connect import worker (Python): activities plus daily HRV, sleep, weight, steps and resting heart rate. |
| [cairn-provider-sdk-go](https://github.com/opencairn-org/cairn-provider-sdk-go) | Go SDK for writing a provider worker, with a test kit and an end-to-end harness. |
| [cairn-provider-sdk-python](https://github.com/opencairn-org/cairn-provider-sdk-python) | The same SDK for Python workers. |
| [cairn-kmp](https://github.com/opencairn-org/cairn-kmp) | Native client for Android, iOS, Linux, Windows and macOS (Kotlin Multiplatform). |
| [cairn-docs](https://github.com/opencairn-org/cairn-docs) | Source of [docs.opencairn.org](https://docs.opencairn.org): self-hosting, usage, architecture, the provider contract. |
| [cairn-site](https://github.com/opencairn-org/cairn-site) | Source of [opencairn.org](https://opencairn.org). |

## Project status

Cairn is a working application that has not reached 1.0. A single self-hosted instance is feature-complete: import, merge, analysis, notifications, passkeys and OIDC sign-in, and the web UI all work end to end. Expect configuration and APIs to keep moving between minor releases; every change is listed in the [changelog](https://github.com/opencairn-org/cairn-core/blob/main/CHANGELOG.md).

## Contributing 🤝

Contributions are welcome, from bug reports to new provider workers. Read the [contribution guide](https://github.com/opencairn-org/cairn-core/blob/main/CONTRIBUTING.md) first; the [provider contract](https://docs.opencairn.org/architecture/provider-contract/) explains how to add a platform without touching the core. Missing a provider you rely on? [Open an issue](https://github.com/opencairn-org/cairn-core/issues).

Security issues go through the process in [SECURITY.md](https://github.com/opencairn-org/cairn-core/blob/main/SECURITY.md), not public issues.

## Tech stack

Go for the server and the Strava worker, SvelteKit for the web UI, Python for the Garmin worker, and Kotlin Multiplatform with Compose for the native client. Data lives in PostgreSQL with TimescaleDB for the 1 Hz streams and PostGIS for segments; NATS JetStream carries jobs between the core and the workers; the API is Connect-RPC plus REST.

The core is licensed under AGPL-3.0. The provider contract, the SDKs and the provider workers are Apache-2.0, so third-party workers and clients carry no copyleft obligations.
