# ManorVue

ManorVue is an all-in-one home control suite for Home Assistant: Home, Audio, TV, a guided Setup Wizard, and Guest Pass.

## Installation

1. Add this repository to the Add-on Store:

   ```text
   https://github.com/ManorVue/manorvue-ha-addon
   ```

2. Install **ManorVue** and start it. Enable **Show in sidebar**.
3. Open **ManorVue** from the sidebar and complete the Setup Wizard.

The add-on installs a prebuilt image for `amd64` or `aarch64` from GitHub Container Registry (`ghcr.io/manorvue/manorvue-addon-{arch}`).

## Supported platforms

| | Supported |
| --- | --- |
| Home Assistant OS | Yes |
| Home Assistant Supervised | Yes |
| Home Assistant Container / Core | No (no Add-on Store) |
| `amd64` | Yes |
| `aarch64` | Yes |

## Using ManorVue

- **Home** shows rooms, scenes, lights, shades, climate, security, and cameras that you include during setup.
- **Audio** groups speakers and zones for playback and volume.
- **TV** provides remotes and streaming apps for the TVs and streaming devices in each room.
- **Setup** (administrators) runs the Setup Wizard, adjusts appearance, and manages Guest Passes.
- **Guest Pass** creates a QR code that opens a limited version of ManorVue for guests on your home Wi-Fi. Each pass has an expiration time, and expired or revoked passes stop working automatically.

## Configuration

```yaml
lan_host: ""
default_max_volume: 60
default_climate_min_f: 68
default_climate_max_f: 74
```

- `lan_host`: hostname or address guests use on your Wi-Fi. Empty uses `homeassistant.local`.
- `default_max_volume`: default Guest Pass volume cap, 10–100.
- `default_climate_min_f` / `default_climate_max_f`: default Guest Pass climate range in °F.

Your rooms, devices, and appearance choices are saved in the add-on's private data (`/data`). The add-on mounts the Home Assistant configuration read-only and does not write to it.

## Network

- The owner interface is available only through Home Assistant Ingress (the sidebar panel).
- Port `8200/tcp` serves Guest Pass links to devices on your local network.

## Updates

When a new version is published, Home Assistant offers the update on the ManorVue add-on page. Updates pull the new prebuilt image.

## Source layout

The `manorvue/` folder is the add-on itself. Its runtime files (`Dockerfile`, `server.mjs`, `core/`, `collectors/`, `dashboards/`, `public/`, and related files) mirror the ManorVue add-on source. The public copy adds `image:` to `config.yaml` and a `build.yaml` that records the Node 22 Alpine base. Release builds are produced by `.github/workflows/build-addon.yml` when a version tag such as `v0.1.57` is pushed; the tag must match `version` in `manorvue/config.yaml`.

## Support

[hello@manorvue.com](mailto:hello@manorvue.com) · [manorvue.com](https://manorvue.com)
