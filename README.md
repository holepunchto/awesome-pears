# **Awesome Pears**

🍐 ⭐️ 🍐 ⭐️ 🍐 ⭐️ 🍐 ⭐️ 🍐 ⭐️ 🍐 ⭐️ 🍐 ⭐️ 🍐 ⭐️ 🍐 ⭐️ 🍐 ⭐️ 🍐 

Collection of awesome things regarding [Pears](https://docs.pears.com).

The Pear Ecosystem is OSS dedicated to facilitating the development,
deployment and discovery of peer-to-peer applications & systems.

🍐 ⭐️ 🍐 ⭐️ 🍐 ⭐️ 🍐 ⭐️ 🍐 ⭐️ 🍐 ⭐️ 🍐 ⭐️ 🍐 ⭐️ 🍐 ⭐️ 🍐 ⭐️ 🍐

## Table of Contents

- [Stack Outline](#stack-outline)
- [Pears Resources](#pears-resources)
- [Quick Install](#quick-install)
- [Deployed P2P with Pear CLI](#deployed-p2p-with-pear-cli)
  - [Production Applications](#production-applications)
  - [Applied Demonstrations](#applied-demonstrations)
  - [Community Deployments](#community-deployments)
- [Learning Resources](#learning-resources)
- [Boilerplates](#boilerplates)
- [Articles](#articles)
- [Videos](#videos)
- [Stack Tools](#stack-tools)
- [Availability](#availability)
- [Testing](#testing)
- [Insights](#insights)
- [Interops](#interops)
- [Native](#native)
- [Engines](#engines)
- [Community Groups](#community-groups)
- [License](#license)

## Stack Outline

* [pear](https://docs.pears.com/reference/pear/cli/) - P2P Deployment & Installation Command Line Interface (CLI)
* [pear-runtime](https://github.com/holepunchto/pear-runtime) - P2P OTA Updates Module
* [hyper*](https://github.com/search?q=org%3Aholepunchto+hyper&type=repositories) module ecosystem - P2P Distribution Primitives
* [auto*](https://github.com/search?q=org%3Aholepunchto+auto&type=repositories) module ecosystem - P2P Coordination Primitives
* [bare](https://github.com/holepunchto/bare) - P2P-first JavaScript Runtime
* [bare-build](https://github.com/holepunchto/bare-build) - Application & Standalone Binary Builds
* [bare-kit](https://github.com/holepunchto/bare-kit) - Native mobile (iOS/Android) bare integration
* [bare*](https://github.com/search?q=org%3Aholepunchto+bare&type=repositories) module ecosystem - Native Primitives

## Pears Resources

* [Install](https://install.pears.com)
* [Docs](https://docs.pears.com)
* [Reference](https://docs.pears.com/reference)
* [How To](https://docs.pears.com/how-to/)
* [News](https://pears.com/news)
* [Repositories](https://github.com/holepunchto)

## Quick Install

Linux & macOS [install script](https://install.pears.com/pear.sh):

```sh
curl https://install.pears.com/pear.sh | sh
```

Windows Powershell [install script](https://install.pears.com/pear.ps1):

```sh
irm https://install.pears.com/pear.ps1 | iex
```

Using `npx`, requires Node.js+npm to be installed on system:

```sh
npx pear
```

Whether via install script or package manager Pear CLI is always installed to the same location:

* macOS: `~/.local/bin/pear`
* Linux: `~/.local/bin/pear`
* Windows: `%LOCALAPPDATA%\Programs\pear\pear.exe`


## Deployed P2P with Pear CLI

These applications are deployed with [pear](https://docs.pears.com/reference/pear/cli/) and can be installed with `pear install pear://<key>` per the pear link in the applications `package.json` `upgrade` field.

### Production Applications

[Keet](https://keet.io) - peer-to-peer private messenger with audio/video calls, groups, broadcasts and more for Desktop & Mobile

[PearPass](https://pass.pears.com) - Open-Source peer-to-peer password manager for Desktop & Mobile.
  * [Desktop Repo](https://github.com/tetherto/pearpass-app-desktop)
  * [Mobile Repo](https://github.com/tetherto/pearpass-mobile-desktop)

### Applied Demonstrations

Reference applications exploring peer-to-peer application delivery in various scenarios.

* [`swap`](https://github.com/holepunchto/swap) terminal program, atomically swap two file paths on-disk, evergreen command with peer-to-peer over-the-air updates
* [`snake`](https://github.com/holepunchto/snake) desktop app, peer-to-peer snake
* [`speedtest-p2p`](https://github.com/holepunchto/speedtest-p2p) tui app, peer-to-peer internet speed test

### Community Deployments

Applications deployed with Pear CLI by independent makers. For project-specific details, support, and updates, refer to the respective project documentation and maintainers. These links are examples of community work; the projects are managed by their respective makers.

<!--
Adding an app? Keep the list alphabetical and copy one row:
  - one desktop screenshot at height="160", or two phone screenshots side by side at height="110",
    linked from your own repo or site
  - app name linked to its homepage, then one or two sentences on what it does
  - repo links on the last line
-->

<table>
<tr>
<td align="center" width="290"><img src="https://capy.ciranda.dev/video/capy-demo-poster.webp" height="160" alt="Capy call between a computer and a phone"></td>
<td><b><a href="https://capy.ciranda.dev">Capy</a></b><br>Peer-to-peer meeting rooms: private calls with notes made on your own device. No accounts, and no servers that can read them.<br><sub><a href="https://github.com/ciranda-dev/capy-releases">Releases &amp; Issues</a></sub></td>
</tr>
<tr>
<td align="center" width="290"><img src="https://raw.githubusercontent.com/ok/mirall/main/docs/media/hero-light.webp" height="160" alt="Mirall space with shared files, transfer progress and members"></td>
<td><b><a href="https://mirall.app">Mirall</a></b><br>Secure large file transfer: terabyte-scale files move directly between devices in private, end-to-end encrypted spaces. No cloud, no accounts.<br><sub><a href="https://github.com/ok/mirall">Desktop Repo</a></sub></td>
</tr>
<tr>
<td align="center" width="290"><img src="https://raw.githubusercontent.com/stickyburn/pear-draw/master/assets/ui-1.webp" height="160" alt="Pear Draw canvas with a hand-drawn diagram"></td>
<td><b><a href="https://github.com/stickyburn/pear-draw">Pear Draw</a></b><br>Infinite canvas, private and peer-to-peer: local-first, live cursors, no registration.<br><sub><a href="https://github.com/stickyburn/pear-draw">Desktop Repo</a></sub></td>
</tr>
<tr>
<td align="center" width="290"><img src="https://raw.githubusercontent.com/peerloomllc/pearcal-native/master/metadata/android/screenshots/Pixel_9_Pro_Framed/light/scene-1.png" height="110" alt="PearCal month view"> <img src="https://raw.githubusercontent.com/peerloomllc/pearcal-native/master/metadata/android/screenshots/Pixel_9_Pro_Framed/light/scene-3.png" height="110" alt="PearCal group sharing"></td>
<td><b><a href="https://peerloomllc.com/pearcal/">PearCal</a></b><br>Shared group calendars that sync directly between devices. Offline-first, with reminders, recurring events and <code>.ics</code> import and export.<br><sub><a href="https://github.com/peerloomllc/pearcal-native">Desktop &amp; Mobile Repo</a></sub></td>
</tr>
<tr>
<td align="center" width="290"><img src="https://raw.githubusercontent.com/peerloomllc/pearcinema/master/metadata/zapstore/01-android-01-library.webp" height="110" alt="PearCinema film library"> <img src="https://raw.githubusercontent.com/peerloomllc/pearcinema/master/metadata/zapstore/04-android-05-player.webp" height="110" alt="PearCinema player"></td>
<td><b><a href="https://peerloomllc.com/pearcinema/">PearCinema</a></b><br>Your self-hosted films and TV, playable anywhere: a peer-to-peer video player for Jellyfin, Emby or a plain folder. No port forwarding, no VPN, no account.<br><sub><a href="https://github.com/peerloomllc/pearcinema">Mobile &amp; Host Repo</a></sub></td>
</tr>
<tr>
<td align="center" width="290"><img src="https://peerloomllc.com/assets/shot-pearcircle-1.jpg" height="110" alt="PearCircle map with family members"> <img src="https://peerloomllc.com/assets/shot-pearcircle-2.jpg" height="110" alt="PearCircle members and saved places"></td>
<td><b><a href="https://peerloomllc.com/pearcircle/">PearCircle</a></b><br>Private live location sharing with the people in your circles, with places, geofences and trips. No accounts, no tracking.<br><sub><a href="https://github.com/peerloomllc/pearcircle">Mobile Repo</a></sub></td>
</tr>
<tr>
<td align="center" width="290"><img src="https://raw.githubusercontent.com/geordangesink/PearDrop-Desktop/main/renderer/assets/logo.png" height="96" alt="PearDrop logo"></td>
<td><b><a href="https://peardrop.online">PearDrop</a></b><br>Direct file sharing: choose your files, share one invite link, and transfer peer to peer. No account.<br><sub><a href="https://github.com/geordangesink/PearDrop-Desktop">Desktop Repo</a> · <a href="https://github.com/geordangesink/PearDrop-Mobile">Mobile Repo</a></sub></td>
</tr>
<tr>
<td align="center" width="290"><img src="https://raw.githubusercontent.com/peerloomllc/pearguard/main/metadata/android/screenshots/Pixel_9_Pro_Framed/light/scene-2.png" height="110" alt="PearGuard rules"> <img src="https://raw.githubusercontent.com/peerloomllc/pearguard/main/metadata/android/screenshots/Pixel_9_Pro_Framed/light/scene-4.png" height="110" alt="PearGuard usage"></td>
<td><b><a href="https://peerloomllc.com/pearguard/">PearGuard</a></b><br>Parental controls without a company in the middle: a parent device manages screen time and app access on a child device directly.<br><sub><a href="https://github.com/peerloomllc/pearguard">Desktop &amp; Mobile Repo</a></sub></td>
</tr>
<tr>
<td align="center" width="290"><img src="https://raw.githubusercontent.com/peerloomllc/pearlist/master/metadata/android/screenshots/Pixel_9_Framed/light/scene-1.png" height="110" alt="PearList lists in a household space"> <img src="https://raw.githubusercontent.com/peerloomllc/pearlist/master/metadata/android/screenshots/Pixel_9_Framed/light/scene-2.png" height="110" alt="PearList grocery list"></td>
<td><b><a href="https://peerloomllc.com/pearlist/">PearList</a></b><br>Shared household lists for groceries, to-dos and chores, kept in sync across everyone's phones. Groceries are sorted into store aisles on the device.<br><sub><a href="https://github.com/peerloomllc/pearlist">Mobile Repo</a></sub></td>
</tr>
<tr>
<td align="center" width="290"><img src="https://raw.githubusercontent.com/peerloomllc/pearoffice/main/metadata/store/desktop/02-sheet.png" height="160" alt="PearOffice spreadsheet with a chart"></td>
<td><b><a href="https://peerloomllc.com/pearoffice/">PearOffice</a></b><br>Spreadsheets, documents and slides you share and edit together live, device to device.<br><sub><a href="https://github.com/peerloomllc/pearoffice">Desktop &amp; Mobile Repo</a></sub></td>
</tr>
<tr>
<td align="center" width="290"><img src="https://raw.githubusercontent.com/peerloomllc/pearpetal/main/metadata/android/screenshots/Pixel_9_Framed/light/scene-1.png" height="110" alt="PearPetal petal dial"> <img src="https://raw.githubusercontent.com/peerloomllc/pearpetal/main/metadata/android/screenshots/Pixel_9_Framed/light/scene-2.png" height="110" alt="PearPetal month view"></td>
<td><b><a href="https://peerloomllc.com/pearpetal/">PearPetal</a></b><br>Private cycle and fertility tracking with on-device predictions, and partner sharing limited to exactly what you choose.<br><sub><a href="https://github.com/peerloomllc/pearpetal">Mobile Repo</a></sub></td>
</tr>
<tr>
<td align="center" width="290"><img src="https://raw.githubusercontent.com/peerloomllc/peartune/master/metadata/store/android/scene-2.webp" height="110" alt="PearTune album library"> <img src="https://raw.githubusercontent.com/peerloomllc/peartune/master/metadata/store/android/scene-4.webp" height="110" alt="PearTune device pairing"></td>
<td><b><a href="https://peerloomllc.com/peartune/">PearTune</a></b><br>Your self-hosted music, playable anywhere: a peer-to-peer music player for Navidrome, Jellyfin or a plain folder. No port forwarding, no VPN, no account.<br><sub><a href="https://github.com/peerloomllc/peartune">Mobile &amp; Host Repo</a></sub></td>
</tr>
<tr>
<td align="center" width="290"><img src="https://raw.githubusercontent.com/peerloomllc/peerloom-seeder/main/docs/img/dashboard-light.png" height="160" alt="PeerLoom Seeder dashboard"></td>
<td><b><a href="https://peerloomllc.com/seeder/">PeerLoom Seeder</a></b><br>An always-on blind seeder that keeps your PeerLoom apps in sync while your phones sleep. It never holds a space's encryption key.<br><sub><a href="https://github.com/peerloomllc/peerloom-seeder">Desktop &amp; Server Repo</a></sub></td>
</tr>
</table>

## Learning Resources

* [P2P From Scratch](https://heartit.tech/category/p2p-systems/) - Fundamentals Series

## Boilerplates

* Desktop
  * [Hello Pear Electron](https://github.com/holepunchto/hello-pear-electron)
* Mobile
  * [Hello Pear React Native](https://github.com/holepunchto/hello-pear-react-native)
* Terminal
  * [Hello Pear Bare](https://github.com/holepunchto/hello-pear-bare) (worker updater)
  * [Hello Pear Bare TUI](https://github.com/holepunchto/hello-pear-bare-tui) (worker updater + TUI)
  * [Hello Pear Daemon](https://github.com/holepunchto/hello-pear-daemon) (daemon updater)
<!--* Hybrid
  * [Hello Pear Bare Native](https://github.com/holepunchto/hello-pear-bare-native)-->
* Local Backend
  * [Hello Pear Worker](https://github.com/holepunchto/hello-pear-worker)

## Articles

* [Pear Revolution](https://pears.com/news/pear-revolution/)
* [Pear Evolution](https://pears.com/news/pear-evolution/)
* [Hello Pear Boilerplates](https://pears.com/news/hello-pear-boilerplates/)

## Videos

* No Servers, No Clouds, No Masters: Make P2P Apps
  * [YouTube](https://www.youtube.com/watch?v=n76zGrt4aRY&t=140s)
  * [GitNation](https://gitnation.com/contents/pear-releasing-production-p2p-apps) (Includes Q&A)

## Stack Tools

Tools that use P2P capabilities but aren't P2P deployed with Pear CLI, `npm` + `node` are peer dependencies for installation and execution.

* [Drives](https://github.com/holepunchto/drives) - seed/mirror LocalDrives/HyperDrives
- [gip-transport](https://github.com/holepunchto/gip-transport) - Support for `git+pear://` Git remote links

## Availability

* [blind-peer](https://github.com/holepunchto/blind-peer) - make a peer that stores  data encrypted for offline peers, forwarding once online
* [blind-peering](https://github.com/holepunchto/blind-peering) - client for `blind-peer`, integrate into app to ensure availability
* [blind-relay](https://github.com/holepunchto/blind-relay) - make an encrypted relay peer for NAT traversal holepunch-fallback 

## Testing

- [brittle](https://github.com/holepunchto/brittle) - TAP test framework for Bare and Node.js
- [@hyperswarm/testnet](https://github.com/holepunchto/hyperswarm-testnet) - Local DHT testnet

## Insights

- [hyperswarm-doctor](https://github.com/holepunchto/hyperswarm-doctor) - Debugging tool for the swarm.
- [slab-hunter](https://github.com/holepunchto/slab-hunter) - Hunt for Buffer slabs indicative of a memory leak.
- [mininet](https://github.com/holepunchto/mininet) - Spin up and interact with virtual networks using Mininet and Node.js.

## Interops

* [hypercore-blob-server](https://github.com/holepunchto/hypercore-blob-server) - streaming HTTP blob server

## Native

* [bare-addon](https://github.com/holepunchto/bare-addon) template repo for creating native C-binding-to-JS Bare modules
* [bare-build](https://github.com/holepunchto/bare-build) application and binary builder, binaries are standalone custom bare builds
* [bare-make](https://github.com/holepunchto/bare-make) optionated build system for native builds, including `bare` itself
* [bare-kit](https://github.com/holepunchto/bare-kit) - Bare on Android & iOS

## Engines

Swap the default V8 engine out of Bare for lighter-weight engines for embedded execution.

Make runtime with engine: `bare-make generate --define BARE_ENGINE=github:holepunchto/<engine>`

Point `bare-build` at runtime for standalones: `bare-build --runtime <alt-engine-runtime>...`

- [libjs](https://github.com/holepunchto/libjs) ABI-stable C bindings to V8 built on libuv.
- [libjsc](https://github.com/holepunchto/libjsc) ABI-compatible replacement for libjs built on JavaScriptCore.
- [libjerry](https://github.com/holepunchto/libjerry) ABI-compatible replacement for libjs built on JerryScript.
- [libmqjs](https://github.com/holepunchto/libmqjs) ABI-compatible replacement for libjs built on Micro QuickJS.
- [libqjs](https://github.com/holepunchto/libqjs) ABI-compatible replacement for libjs built on QuickJS.

## Community Groups

* [Pear Development Room](https://keet.io/chat/#yfo6dbyb4iz9bhhdq6nzq888dto4b4mxttz94i8ttaidrppwnmtehgn4so6u5jy9cfg41x7aoht5egf8354wjaz7eip5am37ie9ffy3gpq4bngkz35fx4f9zxpeo53qt679q4e8bjazbxoo356pz96c9munhaye)

## License

Apache-2.0
