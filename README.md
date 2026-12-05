# Home Assistant Add-on: InfluxDB2

![Local Build][influxdb2-local-build]
![GitHub Release][influxdb2-releases-shield]
![Project Stage][influxdb2-project-stage-shield]
[![License][influxdb2-license-shield]](LICENSE)

![Supports amd64 Architecture][influxdb2-amd64-shield]
![Supports aarch64 Architecture][influxdb2-aarch64-shield]
![Project Maintenance][influxdb2-maintenance-shield]
[![GitHub Activity][influxdb2-commits-shield]][commits]

Home Assistant add-on for InfluxDB2

Scalable datastore for metrics, events, and real-time analytics.

## About

InfluxDB2 is an open source time series database optimized for high-write-volume.
It's useful for recording metrics, sensor data, events,
and performing analytics. It exposes an HTTP API for client interaction and is
often used in combination with Grafana to visualize the data.

This add-on runs InfluxDB v2.x. \
If you are looking for the InfluxDB v1.x build, check out this other add-on [here][Influxdbv1].

The InfluxDB web UI is served directly on port `8086` (no Home Assistant Ingress).

[Read the full add-on documentation][docs]

## FAQ

- Why create another add-on instead of upgrading the current [InfluxDB v1.x Community Add-on][Influxdbv1]?
  - The upgrade path from v1.x to v2.x requires access to the command line and is not a very user-friendly process. The upstream add-on was therefore created from scratch.
- Are Kapacitor and Chronograf still available in this build?
  - No, neither is included, as InfluxDB 2.x now includes a UI and most of the features provided by these other packages.

## Support

Got questions?

You have several options to get them answered:

- Try the [discussion page][githubDiscussions] here on GitHub - or try the [hassio discussion page][githubDiscussions-general].
- The [Home Assistant Discord chat server][discord-ha] for general Home
  Assistant discussions and questions
- The Home Assistant [Community Forum][forum].

You could also [open an issue here][issue] on GitHub.

## How to Install

Just click this link and follow the instructions to add the repository

<a href="https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Ffbiagio%2Fha-influxdb2"><img src="https://my.home-assistant.io/badges/supervisor_addon.svg" target="_blank"></img></a>

## Releases

See the [changelog][changelog] for the list of changes, and the
[GitHub Releases page][releases] for published versions.

## Contributing

This is an active open-source project. Feel free to use the code or contribute to it.

## Credits & Acknowledgements

This project is a fork of [Dattel's Home Assistant InfluxDB2 add-on][dattel-repo],
restarted from release v0.0.1.

A big thank you to [Daniel Tammer (Dattel)][dattel] for creating and maintaining
the original add-on, and to all contributors of the upstream project.

## Authors & contributors

This fork is maintained by [fbiagio][fbiagio]. \
The original idea behind the InfluxDB2 add-on setup is by [Jay Antoney][jantoney]. \
The original setup was inspired by the InfluxDB v1.x add-on from [Franck Nijhof][frenck].

For a full list of all authors and contributors,
check [the contributor's page][contributors].

## License

This project is licensed under the Apache License 2.0.
See [LICENSE](LICENSE) for the full text.

Copyright (c) 2024 Daniel Tammer (original project).

[Influxdbv1]: https://github.com/hassio-addons/addon-influxdb
[dattel]: https://github.com/dattel
[jantoney]: https://github.com/jantoney
[frenck]: https://github.com/frenck
[dattel-repo]: https://github.com/Dattel/homeassistant-influxdb2
[fbiagio]: https://github.com/fbiagio
[contributors]: https://github.com/fbiagio/ha-influxdb2/graphs/contributors
[docs]: https://github.com/fbiagio/ha-influxdb2/blob/main/influxdb2/DOCS.md
[changelog]: https://github.com/fbiagio/ha-influxdb2/blob/main/influxdb2/CHANGELOG.md
[releases]: https://github.com/fbiagio/ha-influxdb2/releases
[issue]: https://github.com/fbiagio/ha-influxdb2/issues
[githubDiscussions-general]: https://github.com/hassio-addons/addon-influxdb/discussions
[githubDiscussions]: https://github.com/fbiagio/ha-influxdb2/discussions
[discord-ha]: https://discord.com/invite/home-assistant
[forum]: https://community.home-assistant.io/
[influxdb2-local-build]: https://img.shields.io/badge/Home%20Assistant%20--%20local%20build-YES-orange.svg
[influxdb2-amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[influxdb2-aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[influxdb2-releases-shield]: https://img.shields.io/github/v/release/fbiagio/ha-influxdb2.svg
[influxdb2-commits-shield]: https://img.shields.io/github/commit-activity/y/fbiagio/ha-influxdb2.svg
[influxdb2-maintenance-shield]: https://img.shields.io/maintenance/yes/2026.svg
[influxdb2-project-stage-shield]: https://img.shields.io/badge/project%20stage-Early%20stage-yellow.svg
[influxdb2-license-shield]: https://img.shields.io/github/license/fbiagio/ha-influxdb2.svg
[commits]: https://github.com/fbiagio/ha-influxdb2/commits/main
