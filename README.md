<p><picture>
  <source media="(max-width: 600px)" srcset="docs/banner-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.svg">
  <img src="docs/banner-light.svg" width="100%" alt="Ping: an add-on for BatteryHub">
</picture></p>

**An official add-on since [BatteryHub 3.1](https://github.com/ferloom/Wireless-Device-Battery-Monitor/releases/tag/v3.1).** To use it, install BatteryHub and switch on *Ping* under *Add-ons*. Nothing from this repository is needed for that.

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/cards-dark.png">
  <img src="docs/cards-light.png" width="100%" alt="The hover card in the dark and the light theme: the ping now, the average, the highest, a row of bars for each server, and your IP address">
</picture></p>

<sub>The hover card, drawn by the add-on's own code with sample data. Left: all is well. Right: a server that slowed down and lost three answers.</sub>

## What it does

- **Up to eight servers,** by IPv4, IPv6 or name, every 1, 2, 5 or 10 seconds.
- **On the taskbar:** the slowest ping, or each server's.
- **On the hover card:** the ping now, the average and the highest, and for each server its loss and a bar for every answer.
- **Colours that say something:** your accent colour is fine, amber is slow, red is much slower or lost. You choose from how many milliseconds a ping is slow.
- **In BatteryHub's 23 languages.** The translations have not been checked by native speakers.

## New here: your IP address on the card

The line at the bottom of the card shows the address you have on the internet and its country, so you can see whether a VPN is on and where it comes out.

It is off until you turn it on in the add-on's settings. It asks Cloudflare, only while the card is open, and keeps nothing.

> [!NOTE]
> This line is not in BatteryHub 3.1. It is proposed in [#1417](https://github.com/ferloom/Wireless-Device-Battery-Monitor/pull/1417) and waits for the author's decision.

## What it connects to

- The servers on your list. At first these are 1.1.1.1 (Cloudflare), 8.8.8.8 (Google) and 9.9.9.9 (Quad9).
- `cloudflare.com/cdn-cgi/trace`, only with *Your IP address on the card* turned on.

## The code

| Path | |
|---|---|
| [`addons/ping`](addons/ping) | The add-on, as in BatteryHub 3.1, with the IP address line |
| [`addons/draw.rs`](addons/draw.rs), [`shared.rs`](addons/shared.rs), [`words.rs`](addons/words.rs) | BatteryHub's own shared modules, unchanged |

```powershell
cargo test --locked --manifest-path addons/ping/Cargo.toml
cargo build --release --locked --manifest-path addons/ping/Cargo.toml
```

This builds the add-on's DLL. BatteryHub loads it as one of its official add-ons, so to run a change of yours, build BatteryHub with it: see [its guide](https://github.com/ferloom/Wireless-Device-Battery-Monitor/blob/main/docs/BUILDING.md).

The add-on is developed in [BatteryHub's repository](https://github.com/ferloom/Wireless-Device-Battery-Monitor/tree/main/addons/ping). Please report problems [there](https://github.com/ferloom/Wireless-Device-Battery-Monitor/issues).

## License

[GPL-3.0](LICENSE), as BatteryHub. BatteryHub is by [ferloom](https://github.com/ferloom).
