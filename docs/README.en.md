# Dozor

[Русский](README.md)

Dozor is a standalone, self-hosted monitoring kit for servers, NAS, network equipment, and environmental sensors. It turns a declarative inventory into configuration for existing observability tools.

A Python Typer CLI validates YAML with Pydantic and renders configuration with Jinja2. Docker Compose runs Prometheus, Grafana, LibreNMS, Alertmanager, ntfy, and Caddy.

Dozor works from its own inventory. The optional Pulse integration uses the API to enrich device inventory.

## Getting started

The project is in design. Start with the [architecture overview in Russian](architecture.md), [architecture decisions in Russian](adr/README.md), and the [bilingual roadmap](../ROADMAP.md). Installation steps will accompany the first deployable release.

The project selected Apache License 2.0 for its own code. Third-party components retain their respective licenses.

## Repository checks

Run `sh scripts/check-foundation.sh` from the repository root. This requires Git and a POSIX shell. GitHub Actions runs the check on pull requests into the default branch and pushes to `main`.

Directories are prepared for upcoming components. Installation, run, and build commands will be documented as those components are added. The `.env.example` file is the local settings template.
