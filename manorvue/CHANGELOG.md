# Changelog

All notable changes to the ManorVue Home Assistant add-on are recorded here.

## 0.1.58 — Fresh-install and multi-platform readiness

- A brand-new install with a missing, empty, or unreadable `config.json` opens the Setup Wizard instead of empty dashboards.
- Sparse or partially written Home Assistant registries no longer stop device discovery.
- Apple TV, Fire TV, Google TV, LG webOS, Samsung, and Cast-only TVs are discovered as room TVs; HomePod speakers are listed under Audio.
- Homes with no TVs show "No TV devices found"; the discontinued Showtime Anytime app was removed from the TV app catalog.
- AirPlay speakers without a device class are picked up as audio zones, and homes with no speakers no longer fall back to a built-in room list.
- Homes without optional hardware (locks, thermostats, garage doors, irrigation, cameras) hide those tabs and cards instead of showing disconnected placeholders.
- No built-in Assist pipeline or Music Assistant entry IDs; Home Assistant uses its preferred pipeline when none is configured.
- Remaining screen-reader labels now read "ManorVue Home".

## 0.1.57 — Public beta milestone

First public packaging of ManorVue as a Home Assistant add-on repository.

- Add-on repository layout for the Home Assistant Add-on Store.
- Prebuilt `amd64` and `aarch64` images published to GitHub Container Registry, so installs do not compile on the device.
- ManorVue add-on version 0.1.57: Home, Audio, TV, Setup Wizard, and Guest Pass, shown in the Home Assistant sidebar as ManorVue.
- Sidebar menu button no longer keeps a focus ring after the Home Assistant sidebar closes.

A later public beta may be labeled `1.0.0-beta`. Until then, releases follow the add-on version in `manorvue/config.yaml`.
