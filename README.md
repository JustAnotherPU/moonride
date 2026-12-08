<div align="center">

<img src="docs/media/home.png" alt="Home page: the PC's apps as cards, the menu open" width="820">

# Moonride

**Moonlight game streaming for the BMW iDrive 7 head unit (MGU).**<br>
Games or the desktop from your PC on the car's centre screen, with the sound on the car's speakers.

[![BMW iDrive 7 (MGU)](https://img.shields.io/badge/BMW-iDrive%207%20%28MGU%29-1C69D4)](#requirements)
[![MGU Store](https://img.shields.io/badge/install-MGU%20Store-555555)](#install)
[![Host: Sunshine, Apollo, Vibepollo](https://img.shields.io/badge/host-Sunshine%20%7C%20Apollo%20%7C%20Vibepollo-555555)](#requirements)
[![GPL-3.0 licence](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)

[Install](#install) · [Settings](#settings) · [Known limits](#known-limits) · [Guide](docs/GUIDE.md) · [Changelog](CHANGELOG.md) · [Write-up](https://everythingpatched.com/posts/moonride/)

<sub>Home: the PC's apps as cards, the "•••" menu open. The screenshots use demo data (a made-up PC and games, no box art).</sub>

</div>

> [!IMPORTANT]
> Moonride is free and not for commercial use. Please don't sell it, charge for installing it, or bundle it in a paid product.

> [!WARNING]
> **Use at your own risk. Moonride is an independent project, not affiliated with or endorsed by BMW, Moonlight,
> NVIDIA, LizardByte (Sunshine), Apollo, Vibepollo, Tailscale or WireGuard; their names are their owners' trademarks
> and are used only to say what Moonride works with.** By default it streams only while the car is parked.

Moonride streams games or the desktop from your PC to the car's centre screen at 1920 x 720, 60 fps. You play with
a USB gamepad, the touchscreen or the iDrive controller. It is installed from the MGU Store. Nothing in it is tied
to one car, PC or network: you pair it with your own PC the first time you open it.

| | |
|---|---|
| ![Gamepads page with the button test](docs/media/gamepads.png) | ![Launching a game](docs/media/launching.png) |
| Gamepads: the USB pad and a live button test | Launching: shown until the stream's first picture |

## Features

| Area | What you get |
| --- | --- |
| Streaming | Games or the desktop at 1920 x 720 (or 1280 x 720), 60 fps, decoded in hardware |
| Sound | The PC's sound on the car's speakers, through the head unit's audio manager |
| Controls | A USB XInput pad with rumble, the touchscreen as a mouse, or the iDrive controller |
| Pairing | Once, with a four-digit PIN entered in the host's web UI |
| Away from home | Through `jap-wireproxy` (your own WireGuard server) or IterioDev's Tailscale, with HEVC through the tunnel |
| Resume | A lost connection keeps the game open on the PC; Moonride retries for 10 minutes and resumes it |
| Statistics | Moonlight's overlay over the game |
| Driving | Parked only by default: above 3 km/h the stream stops |

Details: [Gamepads](docs/GUIDE.md#gamepads), [Sound](docs/GUIDE.md#sound), [Playing over 5G](docs/GUIDE.md#playing-over-5g).

## Requirements

- An iDrive 7 car (MGU, ID7 HMI) with the [MGU Store](https://github.com/robertnisipeanu/mgu-store) installed.
- From the MGU Store: **mgu-render** (0.6.8 or newer) and **mgu-uplink**, connected to a Wi-Fi network (or a USB
  network adapter) that reaches your PC.
- A PC running a GameStream host: [Sunshine](https://github.com/LizardByte/Sunshine), Apollo or Vibepollo.
- A USB gamepad that shows up as an XInput (Xbox 360) controller. Without one, the touchscreen and the iDrive
  controller still work.

All the details: [What you need](docs/GUIDE.md#what-you-need).

## Install

1. In the MGU Store, open **Sources**, add `JustAnotherPU/moonride` and pick the **Releases** channel. Type only
   `owner/repo`: the Store refuses a `:releases` at the end.
2. Add `JustAnotherPU/mgu-apps` on Releases too. It has **Node.js 22** (`jap-node22`), which Moonride's service
   runs on, and `jap-wireproxy`.
3. Install **Moonride**. The Store installs the **Moonride streaming service** (`jap-moonride`), Node.js 22 and
   mgu-render if it is missing.
4. If the Store says a restart is pending, restart the head unit before the first start.
5. In Moonride, **•••** › **Settings**, set **Host IP** to your PC's address. Press **Pair** and enter the PIN in
   the host's web UI (`https://<pc>:47990`) ([First run](docs/GUIDE.md#first-run-pairing)).

To play away from your PC's network: [Playing over 5G](docs/GUIDE.md#playing-over-5g).

## Settings

| Setting | |
|---|---|
| Parked only | On by default. See [Driving](docs/GUIDE.md#driving) |
| Resolution | 1920 x 720 (the whole screen) or 1280 x 720 (pillarboxed) |
| Codec | Auto (HEVC through the tunnel, H.264 on the local network), HEVC always, H.264 always |
| Bitrate | 3 to 20 Mbit/s, 8 by default; capped at 6 Mbit/s through the relay |
| Sound | The car's speakers, or muted |
| Performance statistics | In a game, hold the iDrive controller pressed for 3 s to toggle it |
| Host IP | Your PC's IPv4 address. There is no default |

## Tested on

| | |
|---|---|
| Car | BMW X5 xDrive45e (G05), iDrive 7 (MGU, ID7 HMI), firmware P18_23w44.2-1-3 |
| Renderer | mgu-render 0.6.12 |
| Host | Vibepollo on Windows 11, with a virtual display at the client's resolution |
| Pad | 8BitDo USB adapter in X-input mode |

With plain Sunshine, give the host a 1920 x 720 (or 1280 x 720) display mode ([why](docs/GUIDE.md#tested-on)).
Reports from other cars and hosts are welcome in the issues.

## Known limits

- iDrive 7 (ID7) only, tested on one car (above).
- The stream starts only once the car reports its speed.
- If Moonride is killed mid-stream, the touchpad can stay in its handwriting mode: open Moonride again to clear it.
- The video is not encrypted on the network (the sound is), except through jap-wireproxy or Tailscale.
- A weak Wi-Fi or mobile link shows up as dropped frames: lower the bitrate.
- Popups and the reversing camera cover the stream.
- One stream and one pad at a time. No Bluetooth pads, no microphone.
- The service's control socket is open to every app on the head unit: install only apps you trust.

Details: [docs/GUIDE.md](docs/GUIDE.md#known-limits).

To uninstall, remove Moonride and `jap-moonride` in the MGU Store, then remove the car from the host's paired
clients ([steps](docs/GUIDE.md#uninstall)).

## Development

Repository layout, building, tests and releasing: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Credits

- robertnisipeanu's [MGU Store](https://github.com/robertnisipeanu/mgu-store), which installs Moonride on the car.
- [moonlight-common-c](https://github.com/moonlight-stream/moonlight-common-c), the streaming core.
- The decoder's core files come from robertnisipeanu's [idrive-apps](https://github.com/robertnisipeanu/idrive-apps) (waze-on-cluster).
- The app kit comes from [cauliflowermossgrape/idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps) (MIT).
- IterioDev's Tailscale, from [IterioDev/car-apps](https://github.com/IterioDev/car-apps), is the backup tunnel.

## License

GPL-3.0-or-later ([LICENSE](LICENSE)). Copyright (C) 2026 JustAnotherPU. Third-party components and their licences
are listed in [`THIRD_PARTY_LICENSES/`](THIRD_PARTY_LICENSES).

The code stays under GPL-3.0-or-later. Keeping it free and non-commercial is the author's wish, separate from the licence.
