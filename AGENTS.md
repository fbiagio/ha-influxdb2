# AGENTS.md

## What this repo is
A Home Assistant **Supervisor add-on** (not an integration or standalone app). The single add-on lives in `influxdb2/`; there is no app source tree, test suite, linter, or CI. Behavior comes from YAML manifests, one Dockerfile, and scripts copied into the image.

## Verify changes
- No tests/lint/CI exist. Build with podman (docker is not installed in this environment):
  `podman build -t influxdb2:test influxdb2` (the Dockerfile supplies default `BUILD_FROM`/`BUILD_ARCH`).
- Inspect the built image without starting the add-on (it needs Supervisor/bashio at runtime):
  `podman run --rm --entrypoint /bin/bash influxdb2:test -c 'influxd version; dpkg-query -W influxdb2 influxdb2-cli'`
- Sanity-check manifests: `config.yaml` and `build.yaml` are YAML. `repository.yaml` is **JSON despite the `.yaml` extension** — keep it valid JSON.
- If `shellcheck` is available, run it on bashio scripts after editing them (it is not installed here by default).

## Files that matter
- `influxdb2/config.yaml` — add-on manifest (version, slug, arch, options/schema, ports). Bump `version` for any change meant to be released (Supervisor only updates on a higher version); never change `slug`. The web UI is exposed on port 8086; there is no Ingress.
- `influxdb2/build.yaml` — per-architecture base images (`ghcr.io/hassio-addons/debian-base` 9.6.0 / Debian 13.8).
- `influxdb2/Dockerfile` — downloads the prebuilt InfluxDB 2.10.1 and Influx CLI 2.9.1 `.deb`s; no apt packages and no nginx. Maps `aarch64` → `arm64` for the InfluxDB release artifacts.
- `influxdb2/rootfs/` — copied verbatim to `/` at build time; edits require an image rebuild.
- `repository.yaml` — repository metadata read by the Home Assistant store; must stay at the repo root.

## Dependency pins (gotchas)
- InfluxDB `.deb` comes from `repos.influxdata.com/ubuntu`, the CLI from `dl.influxdata.com`. Confirm a new version exists for both `amd64` and `arm64` before bumping.
- Do not reintroduce nginx or the `sub_filter` Ingress workaround: Ingress was deliberately removed because InfluxDB has no runtime base-path support and the rewrite was fragile. The native UI at `/` on port 8086 needs no rewriting.

## Supported architectures
Only `aarch64` and `amd64` (armv7/armhf/i386 were dropped). Adding one requires changes in all three places: `config.yaml` `arch`, `build.yaml` `build_from`, and the `ARCH` mapping in the Dockerfile, plus confirming upstream `.deb` availability.

## Runtime wiring (`influxdb2/rootfs`)
- s6-overlay v3 services live in `etc/s6-overlay/s6-rc.d/<name>/`: a `type` file and a `run` script, enabled by an empty file in `user/contents.d/<name>`; ordering is set via `dependencies.d/<other>`.
- There are exactly two services: `init-influxdb2` (oneshot, config) and `influxdb2-server` (longrun, `influxd`). Both are bashio scripts (`#!/command/with-contenv bashio`).
- InfluxDB listens on `:8086` (API and web UI at `/`); `config.yaml` maps `8086/tcp: 8086` and `webui` points to it.
- `etc/s6-overlay/s6-rc.d/init-influxdb2/run` rewrites `etc/influxdb/config.toml` at boot (`reporting-disabled`, `tls-*` via `sed`); keep those patterns in sync if you edit that file.
- Data lives in `/data/influxdb2/{engine,influxd.bolt,influxd.sqlite}`; TLS certs are read from `/ssl`; `/share` is mapped read-write.
- `config.yaml` `envvars` names must match `^INFLUXD_([A-Z0-9_])+$`.
- `influxdb2/appamor.txt` is a misspelled, generic AppArmor template that is **not wired in** (`config.yaml` has no `apparmor` key); editing it has no effect.

## Fork and docs
- Fork of `Dattel/homeassistant-influxdb2`, restarted at v0.0.1; keep the Dattel credit/thanks in `README.md`.
- Install links, issue links and badges target `fbiagio/ha-influxdb2`; `README.md` has a Releases section pointing to the changelog and GitHub Releases.
- The `slug` is still `influxdb2`, same as upstream: installing alongside Dattel's add-on can conflict, and v0.0.1 will not appear as an upgrade over 0.3.0.
- `README.md` uses CRLF line endings; added lines make `git diff --check` report trailing whitespace — do not "fix" it.
