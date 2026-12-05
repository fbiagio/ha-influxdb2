# Home Assistant Community Add-on: InfluxDB2

InfluxDB is an open source time series database optimized for high-write-volume.
It's useful for recording metrics, sensor data, events,
and performing analytics. It exposes an HTTP API for client interaction and is
often used in combination with Grafana to visualize the data.

This add-on runs the InfluxDB v2.x build channel. \
For InfluxDB v1.x build channel, remove this add-on and install https://github.com/hassio-addons/addon-influxdb

## Installation

Just click this link and follow the instructions to add the repository

<a href="https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Ffbiagio%2Fha-influxdb2"><img src="https://my.home-assistant.io/badges/supervisor_addon.svg" target="_blank"></img></a>

## First Run

Make sure, that the required port `8086` is not in use by another Addon (e.g. official InfluxDB1) or just alter it to another port. I'm going fine with `8087`. You can just change the post in the addon configurations.

![](../doc-pics/config1.jpg)

After the plugin has been started, please navigate to it's landing page by replacing the ip and the port in the following URL:
http://192.168.1.x:8087

On the first run, you have to fill in a `Username`, `Password`, `Organization Name` and `Bucket Name`.
![](../doc-pics/setup1.jpg)

If you are presented with an `API-Token` please note it down, you will need it later in your homeassistant configuration
![](../doc-pics/setup2.jpg)

## Configuration

### Home Assistant integration

The recommended way is to use the official InfluxDB integration. Connection
settings are configured in the Home Assistant UI and are no longer read from
`configuration.yaml`:

1. Go to **Settings → Devices & services → Add integration**.
2. Search for **InfluxDB** and select it.
3. Enter the URL of this add-on, for example `http://localhost:8086`
   (or `http://<HOME_ASSISTANT_IP>:8086` if you changed the port mapping),
   the API token created on first run, your organization ID and bucket name.

Your organization ID can be obtained from your InfluxDB URL:
`http://<HOME_ASSISTANT_IP>:8086/orgs/<ORGID>`

See the official documentation for all available options:
https://www.home-assistant.io/integrations/influxdb/


### Manual configuration (filters only)

Only filtering and recording options are read from `configuration.yaml`.
Connection settings such as `host`, `port`, `api_version`, `ssl`, `verify_ssl`,
`token`, `organization` and `bucket` are configured through the integration UI
and are ignored in YAML.

Add the following snippet to your `configuration.yaml` and adjust it to your
needs, especially `ignore_attributes`, `include` and `exclude`. After that,
restart Home Assistant to apply the changes.

```yaml
# InfluxDB2
influxdb:
  max_retries: 3
  default_measurement: state
  ignore_attributes:
    - device_class
    - device_type
    - icon
    - source
    - state_class
    - status
    - child_lock
    - linkquality
    - update_str
    - update_available
    - indicator_mode
    - voltage
    - power
    - power_outage_memory
    - latest_version
    - installed_version
    - update
    - power_outage_memory
    - energy
    - current
    - battery
    - humidity
    - temperature
  include:
    entities:
      - sensor.rf433_temp_garten
      - sensor.RF433_temp_pool
      - sensor.stromzaehler_powerconsumption
```

### Options

- `log_level`: general log level for the add-on (default `info`).
- `influxd_log_level`: separate log level for the `influxd` service (default
  `warn`). Supported values are `debug`, `info`, `warn` and `error`.
- `reporting`: when `true` (the default), anonymous usage statistics are
  reported to InfluxData; set to `false` to disable reporting.
- `ssl`: when `true`, InfluxDB is served over TLS using the certificate and key
  below (default `false`).
- `certfile`: TLS certificate file name in `/ssl` (default `fullchain.pem`),
  used when `ssl` is enabled.
- `keyfile`: TLS private key file name in `/ssl` (default `privkey.pem`), used
  when `ssl` is enabled.
- `envvars`: extra environment variables passed to `influxd`, for example:

  ```yaml
  envvars:
    - name: INFLUXD_HTTP_BIND_ADDRESS
      value: ":8086"
  ```

  Variable names must match `^INFLUXD_[A-Z0-9_]+$`.

### Network

The add-on exposes InfluxDB on port `8086/tcp` by default; both the HTTP API and
the web UI are served on this port. Change the host port mapping in the add-on
configuration if `8086` is already in use.

## Integration into Homeassistant

The plugin is started and updated as homeassistant addon.

## Known issues and limitations

The web UI is served directly by InfluxDB on port `8086`; this add-on does not use Home Assistant Ingress.

## Changelog & Releases

Please see the changelog

## Support

I'm trying to support the plugin as long as it's possible. These plugin is only a hobby-project since there is currently no other working influxdb2 plugin available for homeassistant.

If there is any official plugin available in the future, these plugin here will eventually become stale.

In case you found a bug or have a feature request, please open an issue here:
https://github.com/fbiagio/ha-influxdb2/issues

Please keep in mind, that i'm not responsible for any bugs related to the influx database itself because i just use the latest precompliled binaries provided by the author.

## License

You are free to use and modify these plugin but please respect the license for the underlaying influxdb2 and influx-cli binaries


---

# Downsampling?

Downsampling reduces the amount of datapoints in your database. So its easier and faster to work with data over a long period of time.

Personally, i've created 2 buckets. The first buckets holds a datapoint every 15 minutes and the second bucket holds a datapoint every 60 minutes.

In the examples below, replace `home_assistant` with the bucket the integration writes to and `YOUR_ORG` with your organization name.

## 1. Downsample all existing data to the new buckets

```bash
from(bucket: "home_assistant")
  |> range(start: 2020-06-03T00:00:00Z)
  |> filter(fn: (r) => r["_field"] == "value")
  |> aggregateWindow(every: 15m, fn: mean, createEmpty: false)
  |> set(key: "agg_type", value: "mean")
  |> to(bucket: "home_assistant_15m", org: "YOUR_ORG", tagColumns: ["agg_type", "domain", "entity_id", "friendly_name", "source"])
```

```bash
from(bucket: "home_assistant")
  |> range(start: 2020-06-03T00:00:00Z)
  |> filter(fn: (r) => r["_field"] == "value")
  |> aggregateWindow(every: 1h, fn: mean, createEmpty: false)
  |> set(key: "agg_type", value: "mean")
  |> to(bucket: "home_assistant_60m", org: "YOUR_ORG", tagColumns: ["agg_type", "domain", "entity_id", "friendly_name", "source"])
```

## 2. Create a Influx Task for downsampling all future data

```bash
option task = {name: "Downsample_15m", every: 15m, offset: 0m}

from(bucket: "home_assistant")
    |> range(start: -task.every)
    |> filter(fn: (r) => r["_field"] == "value")
    |> aggregateWindow(every: 15m, fn: mean, createEmpty: false)
    |> to(bucket: "home_assistant_15m", org: "YOUR_ORG")
```

```bash
option task = {name: "Downsample_60m", every: 1h, offset: 0m}

from(bucket: "home_assistant")
    |> range(start: -task.every)
    |> filter(fn: (r) => r["_field"] == "value")
    |> aggregateWindow(every: 1h, fn: mean, createEmpty: false)
    |> to(bucket: "home_assistant_60m", org: "YOUR_ORG")
```
