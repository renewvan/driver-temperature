# driver-temperature

1-Wire (DS18B20) temperature sensing driver for the Renewvan bus

Sensing driver: reads every standalone temperature sensor the Pi can see
directly and publishes it as the `temperature` entity (`hub`'s
`schema/temperature.schema.json`). It does **not** publish temperatures that
belong to another entity's hardware: tank water temperature stays on
`driver-tank` (NTC on the ADS1115), battery temperature on `driver-battery`
(Victron feed), ESP32 sensors on the ESPHome firmware. Layout follows
`renewvan/driver-tank`: pure parsing (`sensors.py`), sysfs I/O (`reader.py`),
layered `config.default.ini`/`config.ini` (`config.py`), persistent MQTT
publisher with LWT (`publisher.py`), publish loop (`driver.py`).

## Topics published

Retained, under `renewvan/entity/temperature/<id>/`. `<id>` is the `[sensor.<id>]`
section name from `config.ini`; an unconfigured 1-Wire probe is published
under its serial; the Pi CPU sensor is `cpu`.

**Identity fields** (published at startup, and again after a user edit):
- `driver` — string, this Driver's key (`"temperature"`), the same slug as `renewvan/driver/temperature/info`; names which Driver owns the instance
- `name` — string, label shown on the dashboard (editable)
- `unit` — `"C"` / `"F"`, **display preference only** (editable)
- `source` — `"w1"` (DS18B20) / `"cpu"` (Pi SoC)
- `serial` — string, 1-Wire id, e.g. `28-0000075a1b2c` (`w1` only)

**Live fields** (republished every poll, ~3s default):
- `temperature_c` — number, **always degrees Celsius** regardless of `unit`.
  Skipped (not cleared) while `status` is not `ok`, so consumers must gate on
  `status == "ok"` before rendering it
- `status` — `ok` / `no_reading` (CRC failure, the DS18B20 85.0 °C power-on
  default, unparseable or out-of-range value) / `disconnected` (probe no
  longer on the bus; keeps being polled and recovers on replug)

**Command topics** (unretained, for the dashboard):
- `renewvan/entity/temperature/<id>/name/set` — payload: JSON string, e.g. `"Galley fridge"`
- `renewvan/entity/temperature/<id>/unit/set` — payload: `"C"` or `"F"` (any case)

A valid edit is persisted to `state/<id>.json` and republished retained; it
then **wins over `config.ini`** on every restart, which only supplies the
defaults. Invalid payloads are logged and dropped. If the state file cannot
be written the edit is rejected, so the retained topic never advertises a
value that would be lost on restart.

**Driver liveness:** `renewvan/driver/temperature/health` — `online`/`offline` via MQTT LWT.

**Driver info:** `renewvan/driver/temperature/info` — one retained JSON message
describing this Driver (see [Driver info](#driver-info)). Published on **every
connect, immediately before `online`**, so a consumer that sees `online`
always finds info already retained. It is **never cleared**: it stays retained
when the Driver goes offline or its last will fires, which is what lets a
consumer say "offline, last seen vX".

Payload shapes match `hub`'s `schema/driver-info.schema.json` for info and `hub`'s `schema/temperature.schema.json` for entities.

## Wiring

### DS18B20 probes (1-Wire)

All probes share one data line; each has a unique 64-bit serial.

- VDD → 3.3V, GND → GND, DATA → the chosen GPIO (GPIO4 = pin 7 by default)
- **4.7 kΩ pull-up between DATA and 3.3V** (one resistor for the whole bus)
- Enable the kernel driver, then reboot:
  `dtoverlay=w1-gpio,gpiopin=4` in `/boot/firmware/config.txt`
- List serials: `ls /sys/bus/w1/devices` (entries named `28-...`)

Map a probe to an id and label in `config.ini`:

```ini
[sensor.fridge]
serial = 28-0000075a1b2c
name = Fridge
unit = C
```

No overlay, or no probes: the driver still publishes the CPU sensor.

### Pi CPU

Built in (`/sys/class/thermal/thermal_zone0/temp`). Disable with
`cpu_enabled = false`.

## Development

```bash
git clone git@github.com:renewvan/driver-temperature.git
cd driver-temperature
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -r requirements-test.txt
```

Keep conversion/decision logic in pure functions tested against fixture
values — no MQTT broker or real hardware required for any of it. Before
opening a PR: `pytest tests/ -v` must pass (same command CI runs), and any
change to a published field needs a matching
`hub/schema/temperature.schema.json` update in a `hub` PR (per
`hub/docs/adr/0001-compose-services-via-pinned-images-not-git-submodules.md`,
the two repos are never coupled at build time, only at the schema-version
level).

## Configuration

`config.default.ini` ships every key with a default. Copy
`config.ini.example` to `config.ini` (gitignored) and override only what
differs. Malformed `[sensor.*]` sections (bad serial, unit, duplicate serial,
topic-unsafe id) fail at startup rather than being silently skipped.

`state_dir` (default `<install dir>/state`) must be writable by the service
user, and a mounted volume under Docker, or dashboard edits are lost when the
container is recreated.

## Running

```bash
pip install -r requirements.txt
python -m driver_temperature.main --config config.ini
```

Install `driver_temperature/systemd/driver-temperature.service` to run at boot
(`Restart=on-failure`).

## Testing

```bash
pip install -r requirements.txt -r requirements-test.txt
pytest tests/ -v
```

## Releasing

Start a release from **Actions → Release → Run workflow**, or
`gh workflow run release.yml -f bump=minor` (`patch`, `major`, or `-f version=0.2.0`
to set it explicitly). One run works out the next version from the latest `v*` tag,
tags `main`, creates the GitHub release and builds and publishes
`ghcr.io/<owner>/driver-temperature:<tag>` (and `:latest`), which `hub`'s deployment compose
file pins by tag (never builds from source — see
`hub/docs/adr/0001-compose-services-via-pinned-images-not-git-submodules.md`).

A beta from a feature branch: dispatch the workflow on that branch with **prerelease**
ticked. It runs the tests, publishes only its own tag (never `:latest`) and writes nothing
to `main`. The process is shared by every Renewvan repo and lives in `hub` (`hub/docs/adr/0015-one-release-process-via-reusable-workflows.md`);
this repo's `release.yml` only says what it ships.

The release workflow passes the tag as the `DRIVER_VERSION` build argument, which
the Dockerfile promotes to an environment variable the driver reads (see
[Driver info](#driver-info)). Nothing else carries a version.

## Driver info

The Driver describes itself to the dashboard with a manifest plus two runtime
values. Contract: `hub`'s `schema/driver-info.schema.json` (decision record:
`hub/docs/adr/0011-node-manifest-and-retained-info-topic.md`).

**`manifest.json`** (repo root) is the single source of the static fields:
`driver` (`temperature`, the topic key), `product`, `source`, `publishes`, and
optional `manufacturer` / `homepage`. `version` and `board_serial` are
**forbidden** in it. The image build copies it beside the module
(`driver_temperature/manifest.json`); the Driver reads that copy first and falls
back to the repo-root file for a checkout run.

**`version`** comes from the git release tag and nowhere else. The release
workflow passes it as the `DRIVER_VERSION` build argument, which becomes an
environment variable the Driver reads. When `DRIVER_VERSION` is unset or empty (a
checkout run, a local `docker build`) the Driver reports the literal **`dev`**.
There is no `version` file or `__version__`, and the `pyproject.toml` version
is a fixed placeholder nothing reads.

**`board_serial`** is the `Serial` line of the board's `/proc/cpuinfo`, read once
at start. A default container can read it, so no compose or Dockerfile change
is needed. It is **omitted** (never faked, never `unknown`) when the file is
unreadable, the line is missing or empty, or the value is all zeros.

`driver_temperature/driver_info.py` is a small helper deliberately **copied** into
each Python driver repo rather than shared as a package, so each Driver releases
independently.

**CI gate:** `.github/workflows/manifest.yml` calls hub's reusable manifest workflow,
which validates `manifest.json` against `driver-manifest.schema.json` at a **pinned hub
commit** (`hub-ref`, the same SHA the workflow is pinned with) and fails if a manifest
containing `version` is accepted. Bump both together to adopt a newer contract. To check
locally:

```bash
npx --yes ajv-cli@5 validate -s path/to/hub/schema/driver-manifest.schema.json -d manifest.json
```

## Upgrading from the Device-named release

The publisher concept was renamed Device → Driver with no compatibility shim:

- The identity section in `config.ini` is now `[driver]` (was `[device]`). A live
  `config.ini` that still says `[device]` stops loading until it is edited. `[sensor.<id>]`
  sections are unchanged.
- The release build argument / environment variable is `DRIVER_VERSION` (was `DEVICE_VERSION`).
- The info payload key is `driver` (was `device`); clear the old retained message once:
  `mosquitto_pub -r -n -t renewvan/driver/temperature/info`.
