<a href="https://github.com/jizzzzz/PiRemote">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img alt="jizzzzz: embedded firmware, Raspberry Pi tools and self-hosted software" src="assets/header-dark.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://github.com/jizzzzz/PiRemote/releases/latest"><img alt="Latest Pi Remote release" src="https://img.shields.io/github/v/release/jizzzzz/PiRemote?label=Pi%20Remote&style=for-the-badge&color=c51a4a&logo=raspberrypi&logoColor=white"></a>
  <a href="https://jizzzzz.github.io/PiRemote/"><img alt="Pi Remote website" src="https://img.shields.io/badge/website-docs-1b7f72?style=for-the-badge&logo=githubpages&logoColor=white"></a>
  <a href="https://github.com/jizzzzz/PiRemote/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/jizzzzz/PiRemote?style=for-the-badge&logo=github&label=stars&color=30363d"></a>
</p>

I write firmware that talks to hardware, and the small tools that make that hardware easier to test and use.
I like simple systems, real measurements and automation that asks before it acts.

## <img src="assets/icons/rocket.svg" width="28" height="28" alt=""> Featured: Pi Remote

<a href="https://github.com/jizzzzz/PiRemote">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/piremote-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/piremote-light.svg">
    <img alt="Pi Remote: control a Raspberry Pi from a Windows PC over one encrypted PiLink connection" src="assets/piremote-dark.svg" width="100%">
  </picture>
</a>

**Share one keyboard and mouse between a Windows PC and a Raspberry Pi.** It's a lightweight, open-source
alternative to Synergy, Barrier and Input Leap, built for the Pi and for Wayland.

- <img src="assets/icons/mouse.svg" width="18" height="18" alt=""> **Move the mouse off the edge of your PC screen** and it carries on onto the Pi. The keyboard follows.
- <img src="assets/icons/clipboard.svg" width="18" height="18" alt=""> **Clipboard text and files** go both ways. Touchpad **gestures** run Pi actions.
- <img src="assets/icons/lock.svg" width="18" height="18" alt=""> **Encrypted and paired:** one link on UDP/TCP 4260, with no VNC, no fixed IP and no cloud account.
- <img src="assets/icons/window.svg" width="18" height="18" alt=""> **Windows tray app** with a per-user installer: **no admin rights needed**.
- <img src="assets/icons/raspberry.svg" width="18" height="18" alt=""> **Raspberry Pi side:** the `pilink` user service, a CLI, a tray icon and a settings window. Works on any Linux box with `uinput`.

<p>
  <a href="https://github.com/jizzzzz/PiRemote/releases/latest"><b><img src="assets/icons/download.svg" width="18" height="18" alt=""> Download</b></a> ·
  <a href="https://jizzzzz.github.io/PiRemote/"><b><img src="assets/icons/book.svg" width="18" height="18" alt=""> Docs</b></a> ·
  <a href="https://github.com/jizzzzz/pilink"><b><img src="assets/icons/raspberry.svg" width="18" height="18" alt=""> Pi source</b></a> ·
  <a href="https://github.com/jizzzzz/pi-remote-windows"><b><img src="assets/icons/window.svg" width="18" height="18" alt=""> Windows source</b></a> ·
  <a href="https://jizzzzz.github.io/2026/12/10/windows-keyboard-mouse-on-a-raspberry-pi-under-wayland.html"><b><img src="assets/icons/book.svg" width="18" height="18" alt=""> How it works</b></a>
</p>

> If Pi Remote saves you a second keyboard, a <img src="assets/icons/star.svg" width="16" height="16" alt=""> star on the [repo](https://github.com/jizzzzz/PiRemote) helps other Pi users find it.

## <img src="assets/icons/battery.svg" width="28" height="28" alt=""> BMS Bench

<a href="https://github.com/jizzzzz/bms-bench">
  <img alt="BMS Bench: two battery cells through discharge, rest and CC-CV charge" src="https://raw.githubusercontent.com/jizzzzz/bms-bench/main/docs/images/dark-history.png" width="100%">
</a>

**Open-source battery monitor for the Raspberry Pi.** Reads BMS / fuel-gauge chips directly over I²C, or
telemetry from a microcontroller over UART or Bluetooth LE.

- <img src="assets/icons/chart.svg" width="18" height="18" alt=""> Live cards per battery, history charts, charge / discharge events and alerts.
- <img src="assets/icons/microscope.svg" width="18" height="18" alt=""> Energy, round-trip efficiency, DC resistance, capacity and time-to-full estimates.
- <img src="assets/icons/disk.svg" width="18" height="18" alt=""> Long sessions recorded with crash recovery; replay them later. Try it without hardware using the demo session.
- <img src="assets/icons/road.svg" width="18" height="18" alt=""> Next: any number of battery packs and support for any I²C BMS chip ([roadmap](https://github.com/jizzzzz/bms-bench/blob/main/docs/ROADMAP.md)).

<p>
  <a href="https://github.com/jizzzzz/bms-bench/releases/latest"><b><img src="assets/icons/download.svg" width="18" height="18" alt=""> Release</b></a> ·
  <a href="https://github.com/jizzzzz/bms-bench#readme"><b><img src="assets/icons/book.svg" width="18" height="18" alt=""> README</b></a> ·
  <a href="https://github.com/jizzzzz/bms-bench/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22"><b><img src="assets/icons/hand.svg" width="18" height="18" alt=""> Good first issues</b></a>
</p>

## <img src="assets/icons/plate.svg" width="28" height="28" alt=""> Restaurant Manager

<a href="https://github.com/jizzzzz/restaurant-manager">
  <img alt="Restaurant Manager: taking an order, splitting the payment, bills, day closing and reports" src="https://raw.githubusercontent.com/jizzzzz/restaurant-manager/main/docs/demo.gif" width="100%">
</a>

**Offline POS, KOT, GST bills, expenses and profit reports for Indian restaurants.** One PC, no internet,
no subscription. Python + Qt 6, on Windows, Linux and Raspberry Pi.

- <img src="assets/icons/receipt.svg" width="18" height="18" alt=""> Tax invoices with CGST/SGST, numbered per financial year, on 58/80 mm thermal printers or A4.
- <img src="assets/icons/scooter.svg" width="18" height="18" alt=""> Dine-in, takeaway, delivery and Swiggy/Zomato orders (GST under section 9(5) handled).
- <img src="assets/icons/bars.svg" width="18" height="18" alt=""> Day closing with a cash count, profit and GST reports, and Excel export for the accountant.

<p>
  <a href="https://github.com/jizzzzz/restaurant-manager/releases/latest"><b><img src="assets/icons/download.svg" width="18" height="18" alt=""> Download</b></a> ·
  <a href="https://github.com/jizzzzz/restaurant-manager#readme"><b><img src="assets/icons/book.svg" width="18" height="18" alt=""> README</b></a>
</p>

## <img src="assets/icons/microscope.svg" width="28" height="28" alt=""> Open-source contributions

Bugs I found, fixed and tested in projects other people depend on:

| Project | Fix | Status |
| --- | --- | --- |
| [Zephyr RTOS](https://github.com/zephyrproject-rtos/zephyr) | [ZMS: a write after a power cut no longer programs over torn data](https://github.com/zephyrproject-rtos/zephyr/pull/128922) (silent data loss on NOR flash) | ![PR status](https://img.shields.io/github/pulls/detail/state/zephyrproject-rtos/zephyr/128922?style=flat-square&label=) |
| [Eclipse ThreadX LevelX](https://github.com/eclipse-threadx/levelx) | [NAND: no data loss after a reset during a block copy](https://github.com/eclipse-threadx/levelx/pull/106), with a power-cut regression test | ![PR status](https://img.shields.io/github/pulls/detail/state/eclipse-threadx/levelx/106?style=flat-square&label=) |
| [Analog Devices MSDK](https://github.com/analogdevicesinc/msdk) | [MAX32657: CRC driver builds again](https://github.com/analogdevicesinc/msdk/pull/1665) | ![PR status](https://img.shields.io/github/pulls/detail/state/analogdevicesinc/msdk/1665?style=flat-square&label=) |
| [Raspberry Pi pplug-power](https://github.com/raspberrypi-ui/pplug-power) / [libfm](https://github.com/raspberrypi-ui/libfm) | Panel crash backport for Bookworm; libfm `Schemes=` crash fix | [#7](https://github.com/raspberrypi-ui/pplug-power/pull/7) closed (Bookworm gets security fixes only; fixed upstream on Trixie) · [#3](https://github.com/raspberrypi-ui/libfm/pull/3) ![PR status](https://img.shields.io/github/pulls/detail/state/raspberrypi-ui/libfm/3?style=flat-square&label=) |

Write-up: [Cut the power at every flash write](https://jizzzzz.github.io/2026/12/10/cut-the-power-at-every-flash-write.html), how one test found data-loss bugs in two flash stores.

## <img src="assets/icons/wrench.svg" width="28" height="28" alt=""> Also building

| | Project | What it is | Stack |
| :-: | --- | --- | --- |
| <img src="assets/icons/brain.svg" width="24" height="24" alt=""> | **Office** | Self-hosted AI workspace with a Linux desktop client and a private host console | Python · Shell · systemd |
| <img src="assets/icons/antenna.svg" width="24" height="24" alt=""> | **BLE peripheral** | Bluetooth LE peripheral firmware with GATT services on Zephyr RTOS | C · Zephyr · CMake |
| <img src="assets/icons/microscope.svg" width="24" height="24" alt=""> | **Embedded experiments** | Firmware on nRF54L15, ESP32, RP2040, STM32 and AVR boards | C · C++ · PlatformIO |

<sub>These are private for now. They'll be published here once they're ready to share.</sub>

## <img src="assets/icons/toolbox.svg" width="28" height="28" alt=""> Toolbox

| Firmware | Pi & Linux | Tooling |
| --- | --- | --- |
| ![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Zephyr](https://img.shields.io/badge/Zephyr-AF2B83?style=flat-square&logo=zephyrproject&logoColor=white) ![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=flat-square&logo=platformio&logoColor=white) | ![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-C51A4A?style=flat-square&logo=raspberrypi&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Shell](https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white) | ![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white) ![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |

## <img src="assets/icons/compass.svg" width="28" height="28" alt=""> How I work

- **Plan first.** No change goes in until the plan is approved.
- **Build in CI.** Heavy toolchains run in CI, not on an old laptop.
- **Measure, don't guess.** Real numbers only, no made-up benchmarks.
- **Keep it small.** Simple self-hosted tools beat another subscription.

<p align="center">
  <img alt="Profile views" src="https://komarev.com/ghpvc/?username=jizzzzz&style=flat-square&color=c51a4a&label=profile+views">
</p>
