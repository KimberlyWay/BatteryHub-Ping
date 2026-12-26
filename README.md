# Ping add-on for BatteryHub

An add-on for [BatteryHub](https://github.com/ferloom/Wireless-Device-Battery-Monitor): the ping of your servers on the taskbar, and a hover card with a bar for every answer.

![The hover card, dark and light](card.png)

**It is an official add-on since [BatteryHub 3.1](https://github.com/ferloom/Wireless-Device-Battery-Monitor/releases/tag/v3.1).** To use it, install BatteryHub and switch on *Ping* under *Add-ons*; nothing from here is needed.

It is developed further in BatteryHub's repository, in [`addons/ping`](https://github.com/ferloom/Wireless-Device-Battery-Monitor/tree/main/addons/ping). Please report problems and send changes [there](https://github.com/ferloom/Wireless-Device-Battery-Monitor/issues). This repository keeps the first version, as it was proposed for BatteryHub 3.0, and is no longer updated. The version in BatteryHub has changed since: its list of servers, for example, is on the add-on's settings page.

## What this first version does

- Pings up to eight servers (IPv4, IPv6 or a name) every 1, 2, 5 or 10 seconds.
- Shows the slowest ping on the taskbar, or each server's.
- The card shows the average, the highest, and for each server its loss, its ping and the last answers: accent colour, amber from the ping you call slow, red for much slower or lost.
- One lost answer is not shown as an outage; two in a row are.
- The list of servers opens from the widget's menu: right-click, *Ping*, *Servers...*
- All 23 languages of BatteryHub. The translations have not been checked by native speakers.

It connects only to the servers on the list: at first 1.1.1.1 (Cloudflare), 8.8.8.8 (Google) and 9.9.9.9 (Quad9).

## Contents

| Path | |
|---|---|
| `addons/ping` | The add-on |
| `addons/draw.rs`, `shared.rs`, `words.rs` | BatteryHub's own shared modules, unchanged |
| `ping-addon.patch` | The whole change to BatteryHub as one commit: the add-on, its entry in the list, translations of its name, CI, README and docs |

## Build

The add-on alone:

```powershell
cargo test --locked --manifest-path addons/ping/Cargo.toml
cargo build --release --locked --manifest-path addons/ping/Cargo.toml
```

Into the BatteryHub of that time (the patch was made on commit `3cfa20e`; BatteryHub 3.1 has the add-on already):

```powershell
git am ping-addon.patch
```

## Tested

- With the patch, the tests of BatteryHub, its add-ons and its setup pass (Windows, MSVC).
- It runs inside a BatteryHub built with the patch on Windows 11 x64. The ARM64 build compiles but has not been run.

## License

GPL-3.0, as BatteryHub.
