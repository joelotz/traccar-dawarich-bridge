# traccar-dawarich-bridge

Copy every position from a [Traccar](https://www.traccar.org/) server into
[Dawarich](https://dawarich.app/), with **no data loss**, each tracked device sent to
**its own Dawarich user**.

Traccar stays your live map and alerting engine (the system of record). Dawarich gets a
complete, rebuildable copy for timelines, visits and statistics. The bridge is a small
Python service that sits between them.

```
phones / trackers ──> Traccar (system of record, live map, alerts)
                          │  read-only, polled every 30 s
                          ▼
                   traccar-dawarich-bridge ──> Dawarich (one user per person)
```

> **Status: pre-release.** The code is being extracted from a deployment that has run
> in production since December 2026 (Traccar 6.18.1 + Dawarich 1.25.0, a family of phones
> running Traccar Client). This README describes that working version. Code, container
> image and tests will be published here shortly; see the [Roadmap](#roadmap).

## Why not just...

Dawarich users who also want Traccar have two options today:

| Option | What you lose |
|---|---|
| Point the phone **straight at Dawarich's** `/api/v1/traccar/points` endpoint | Traccar itself: no live map, no geofences or alerts, no hardware trackers, no Home Assistant integration. |
| Use Traccar's built-in **`forward.url`** to push each position to Dawarich | One HTTP request per position; positions can be lost while Dawarich is down or restarting; awkward to send different devices to different Dawarich users; no way to backfill history. |
| **Fan out from the phone**: a client that uploads each fix to several services at once (for example [Colota](https://github.com/dietrichmax/colota) on Android) | Works only for phones that run that client (hardware trackers and other platforms are left out); every destination keeps its own copy, so copies drift and none can be rebuilt from another; each phone holds a credential for every destination, and every destination must be reachable from the internet; adding or changing a destination means touching every phone. |

This bridge is for when you want **both**: Traccar in front, Dawarich as the timeline.
Traccar stays the one place every device reports to, including hardware trackers that
only Traccar understands, and the bridge copies from there.

Phone-side fan-out has real advantages too: there is no bridge to run, and Dawarich
still gets data while Traccar is down. If every device you track is a phone that can run
such a client and you don't need Traccar's features, it is a simpler setup.

## Benefits

- **No data loss.** The bridge keeps a watermark (the last Traccar position id it
  delivered) and only advances it **after Dawarich has accepted the batch**. If Dawarich
  is down for an hour, the bridge just builds a backlog and drains it on recovery.
- **No duplicates.** Dawarich has a unique index on `(user, timestamp, position)`, so a
  batch replayed after a crash creates nothing new. The bridge needs no dedupe of its own.
- **One Dawarich user per device.** A small table maps each Traccar device to a
  Dawarich API key: each person gets their own timeline. Devices not in the table (for
  example vehicles) are skipped and never block the others.
- **Batched.** Positions go to Dawarich's batch endpoint (`POST /api/v1/points`), up to
  500 per request, so a large backlog or a full backfill is fast.
- **Rebuildable.** Traccar holds the full history. Reset the watermark to `0` and the
  bridge replays everything into a fresh (or repaired) Dawarich.
- **Correct units.** Traccar stores speed in knots and battery as a percent; Dawarich
  wants m/s and a 0-1 fraction. The bridge converts both, plus accuracy, altitude,
  course and charging state.
- **Read-only and isolated.** The bridge connects to Traccar's database as a role that
  can only `SELECT` two tables. It cannot change or delete anything in Traccar.
- **Observable.**
  - `GET /` on the health port returns JSON (`ok`, `watermark`, age of the last
    successful cycle, last error) and answers **503** when the bridge is stalled, ready for
    Docker health checks or uptime monitors.
  - `GET /influx` returns InfluxDB line protocol for Telegraf: bridge state, and **seconds
    since each person's device last reported**, labelled by person name (never by device
    id, which is the device's credential). Alert on "phone silent for 45 minutes" from
    that.
- **Private logs.** No coordinates and no API keys are written to the log.

## Constraints

Read these before you deploy:

- **Traccar must use PostgreSQL.** The bridge reads `tc_positions` and `tc_devices`
  directly. Traccar's default H2 database and MySQL are **not supported yet** (a
  REST-API mode that works with any database is on the roadmap).
- **Traccar must run in UTC.** Traccar writes JVM-local time into Postgres
  `timestamp without time zone` columns. If the Traccar container has `TZ` set to
  anything but UTC, every timestamp will be shifted by your UTC offset. Run Traccar with
  `TZ=UTC` (the web UI still shows local time).
- **Tested versions:** Traccar 6.18.1 (Postgres 17) and Dawarich 1.25.0. Other versions
  will probably work, but Traccar schema changes or Dawarich API changes can break the
  bridge. Pin your versions.
- **Near-live, not live.** Dawarich lags Traccar by up to one poll interval (30 s by
  default). Use Traccar for anything that needs to be instant.
- **The bridge must reach both the Traccar database and Dawarich.** In practice that
  means running it on the same Docker network or host as Traccar.
- **Dawarich API keys travel in the query string** (`?api_key=`) today. The bridge keeps
  them out of its own logs, but keep bridge-to-Dawarich traffic on a private network, not
  through a logging proxy. Moving the key to a header is on the roadmap.
- **One direction only.** Traccar to Dawarich. Imports done in Dawarich (for example
  Google Timeline) never flow back to Traccar.
- **Provided as-is.** This is a homelab project shared in case it helps. Issues and pull
  requests are welcome; support is best-effort.

## Usage

### 1. Give the bridge read-only access to Traccar

Run once in Traccar's database (as the Traccar DB owner):

```sql
CREATE ROLE bridge_ro LOGIN PASSWORD 'choose-a-long-random-password';
GRANT CONNECT ON DATABASE traccar TO bridge_ro;
GRANT USAGE ON SCHEMA public TO bridge_ro;
GRANT SELECT ON tc_positions, tc_devices TO bridge_ro;
```

### 2. Collect the device map

For each person, note:

- the **Traccar device identifier** (`uniqueId`, the "Device identifier" in Traccar
  Client);
- the **Dawarich API key** of that person's Dawarich user (Dawarich: Settings, API key).

Treat both as secrets. With Traccar Client, the device identifier is the only thing that
authenticates a phone.

### 3. Configure

All settings are environment variables:

| Variable | Required | Default | Meaning |
|---|---|---|---|
| `TRACCAR_DB_DSN` | yes | | Postgres connection string for the read-only role, e.g. `postgresql://bridge_ro:PASSWORD@traccar_db:5432/traccar` |
| `DAWARICH_URL` | yes | | Base URL of Dawarich as the bridge reaches it, e.g. `http://dawarich_app:3000` |
| `BRIDGE_DEVICE_KEYS` | yes | | JSON object `{"<traccar uniqueId>": "<dawarich api key>"}` |
| `BRIDGE_DEVICE_NAMES` | no | `{}` | JSON object `{"<traccar uniqueId>": "<person>"}`. Enables per-person "last report" metrics on `/influx` |
| `BRIDGE_POLL_SECONDS` | no | `30` | Poll interval. The health check reports stalled after 4 intervals without a successful cycle |
| `BRIDGE_BATCH_SIZE` | no | `500` | Positions per poll; a full batch means backlog, and the bridge polls again at once |
| `BRIDGE_STATE_FILE` | no | `/state/watermark.json` | Where the watermark is kept. Put it on a volume |
| `BRIDGE_HEALTH_PORT` | no | `8099` | Port for `/` (health JSON) and `/influx` (metrics) |

Example `bridge.env` (keep it mode `0600`):

```dotenv
TRACCAR_DB_DSN=postgresql://bridge_ro:CHANGE_ME@traccar_db:5432/traccar
DAWARICH_URL=http://dawarich_app:3000
BRIDGE_DEVICE_KEYS={"PHONE_ID_ALICE": "DAWARICH_KEY_ALICE", "PHONE_ID_BOB": "DAWARICH_KEY_BOB"}
BRIDGE_DEVICE_NAMES={"PHONE_ID_ALICE": "alice", "PHONE_ID_BOB": "bob"}
```

### 4. Run it next to Traccar and Dawarich

```yaml
services:
  traccar-dawarich-bridge:
    image: ghcr.io/joelotz/traccar-dawarich-bridge:latest   # published with the first release
    restart: unless-stopped
    env_file: [bridge.env]
    volumes:
      - bridge_state:/state     # must be writable by uid 1000
    ports:
      - "8099:8099"             # health + metrics; keep it on your LAN
    networks: [location]        # the network Traccar's DB and Dawarich are on

volumes:
  bridge_state:

networks:
  location:
    external: true
```

Dawarich settings that matter when the bridge talks to it over a Docker network:

- `APPLICATION_HOSTS` must include the hostname the bridge uses (e.g. `dawarich_app`),
  or Dawarich rejects the requests.
- Keep `APPLICATION_PROTOCOL=http` for that internal address. With `https`, Dawarich
  redirects the bridge's plain-HTTP calls. Terminate TLS for users at your reverse proxy.

### 5. Check it

```console
$ curl -s http://localhost:8099/
{"ok": true, "watermark": 31, "last_success_age_s": 9, "last_error": null}

$ curl -s http://localhost:8099/influx
location_bridge ok=1i,watermark=31i,last_success_age_s=9i
location_device,person=alice last_report_age_s=14i
location_device,person=bob last_report_age_s=1i
```

## Operations

- **Backfill or rebuild Dawarich:** stop the bridge, set the watermark to 0, start it.
  Existing points are not duplicated.
  ```sh
  docker run --rm -v <project>_bridge_state:/s alpine \
    sh -c 'echo "{\"watermark\": 0}" > /s/watermark.json'
  ```
- **Add a person:** add their device id and Dawarich key to `BRIDGE_DEVICE_KEYS` (and
  `BRIDGE_DEVICE_NAMES`), restart the bridge. To also import their past positions, reset
  the watermark as above.
- **Dawarich down:** nothing to do. The health check goes to 503 after four missed
  intervals, and the backlog drains when Dawarich is back.
- **Upgrades:** after upgrading Traccar or Dawarich, check the health endpoint and the
  last positions in Dawarich.

## How it works

Every poll interval:

1. Read up to `BRIDGE_BATCH_SIZE` rows from `tc_positions` with `id > watermark`, in id
   order, joined to `tc_devices` for the device identifier.
2. Group them by Dawarich API key; drop devices that are not in the map.
3. Convert each position to a Dawarich GeoJSON feature and `POST` one batch per user to
   `/api/v1/points`.
4. Advance the watermark to the highest id seen. If a user's batch failed, stop just
   before that batch's first position instead, so it and everything after it are retried
   next cycle.
5. Write the watermark atomically (temp file + rename).

The bridge does not write to Traccar and keeps no state besides the watermark.

## Roadmap

- [ ] Publish the code, tests and a multi-arch image (amd64 + arm64) on GHCR, with CI
- [ ] **REST-API mode:** read positions through Traccar's API with a read-only Traccar
      user, so H2 and MySQL installs work too
- [ ] Send the Dawarich API key in a header instead of the query string, if Dawarich
      accepts it
- [ ] Configuration file (YAML or TOML) as an alternative to JSON in environment variables
- [ ] Documented upgrade testing against new Traccar and Dawarich releases

## License

[MIT](LICENSE)
