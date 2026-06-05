# Blackbox Robotics Labs

Blackbox Robotics builds robot incident evidence infrastructure.

Robots already produce telemetry, video references, safety events, operator input, controller logs, and model decisions. Blackbox turns those scattered records into bounded evidence packets, proof receipts, and review workflows for deployed robot incidents.

Canonical site: [blackboxrobotics.xyz](https://blackboxrobotics.xyz)

## Current Focus

- Offchain robot incident evidence packets
- Onchain proof receipts that do not expose raw telemetry
- Command ownership reconstruction across autonomy, operator, and safety control
- Review markets for verifiers, underwriters, OEMs, and fleet safety teams
- Public packet fixtures, validation scripts, CI checks, and readiness reports

## Main Repository

[`blackbox-protocol`](https://github.com/BlackboxRoboticsLabs/blackbox-protocol)

The main repo contains the website, whitepaper, packet schema, sample incident packets, proof receipt generator, validation scripts, readiness report, and `IncidentReceiptRegistry` contract target.

## Evidence Boundary

Blackbox currently publishes seeded incident packets and live-ready proof receipt artifacts. It does not claim production fleet deployment, legal fault assignment, safety certification, insurer approval, or a live mainnet registry.
