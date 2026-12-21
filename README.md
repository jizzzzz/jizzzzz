<a href="https://github.com/jizzzzz/PiRemote">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img alt="jizzzzz: embedded firmware, Raspberry Pi tools and self-hosted software" src="assets/header-dark.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://github.com/jizzzzz/PiRemote/releases/latest"><img alt="Latest Pi Remote release" src="https://img.shields.io/github/v/release/jizzzzz/PiRemote?label=Pi%20Remote&style=for-the-badge&color=c51a4a&logo=raspberrypi&logoColor=white"></a>
  <a href="https://jizzzzz.github.io/PiRemote/"><img alt="Pi Remote docs" src="https://img.shields.io/badge/website-docs-1b7f72?style=for-the-badge&logo=githubpages&logoColor=white"></a>
  <a href="https://github.com/jizzzzz/PiRemote/stargazers"><img alt="Pi Remote stars" src="https://img.shields.io/github/stars/jizzzzz/PiRemote?style=for-the-badge&logo=github&label=stars&color=30363d"></a>
</p>

I build embedded firmware and practical tools for Raspberry Pi, Linux and Windows, with a focus on hardware, clear measurements and useful automation.

## <img src="assets/icons/rocket.svg" width="28" height="28" alt=""> Featured project: Pi Remote

<a href="https://github.com/jizzzzz/PiRemote">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/piremote-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/piremote-light.svg">
    <img alt="Pi Remote: control a Raspberry Pi from a Windows PC over one encrypted PiLink connection" src="assets/piremote-dark.svg" width="100%">
  </picture>
</a>

**Use one keyboard and mouse across a Windows PC and Raspberry Pi.** Pi Remote is an open-source alternative to Synergy, Barrier and Input Leap, built for Raspberry Pi and Wayland.

- Encrypted pairing, shared clipboard for text and files, and touchpad gestures for Pi actions.
- Windows tray app with a per-user installer; no admin rights needed.
- Raspberry Pi service, CLI and settings window; works on Linux systems with uinput.

<p>
  <a href="https://github.com/jizzzzz/PiRemote/releases/latest"><b><img src="assets/icons/download.svg" width="18" height="18" alt=""> Download</b></a> ·
  <a href="https://jizzzzz.github.io/PiRemote/"><b><img src="assets/icons/book.svg" width="18" height="18" alt=""> Docs</b></a> ·
  <a href="https://github.com/jizzzzz/pilink"><b><img src="assets/icons/raspberry.svg" width="18" height="18" alt=""> Pi source</b></a> ·
  <a href="https://github.com/jizzzzz/pi-remote-windows"><b><img src="assets/icons/window.svg" width="18" height="18" alt=""> Windows source</b></a> ·
  <a href="https://jizzzzz.github.io/2026/12/10/windows-keyboard-mouse-on-a-raspberry-pi-under-wayland.html"><b><img src="assets/icons/book.svg" width="18" height="18" alt=""> How it works</b></a>
</p>

## <img src="assets/icons/microscope.svg" width="28" height="28" alt=""> Open-source contributions

Selected fixes for projects I use and rely on. Status badges update with each project’s review status.

| Project | Contribution | Status |
| --- | --- | --- |
| [MicroPython](https://github.com/micropython/micropython) | [Keep same-named Xtensa sections in separate GOT entries](https://github.com/micropython/micropython/pull/20109) | ![PR status](https://img.shields.io/github/pulls/detail/state/micropython/micropython/20109?style=flat-square&label=) |
| [Zephyr RTOS](https://github.com/zephyrproject-rtos/zephyr) | [Prevent programming over torn data after a power cut](https://github.com/zephyrproject-rtos/zephyr/pull/128922) | ![PR status](https://img.shields.io/github/pulls/detail/state/zephyrproject-rtos/zephyr/128922?style=flat-square&label=) |
| [Eclipse ThreadX LevelX](https://github.com/eclipse-threadx/levelx) | [Prevent NAND data loss after reset during a block copy](https://github.com/eclipse-threadx/levelx/pull/106) | ![PR status](https://img.shields.io/github/pulls/detail/state/eclipse-threadx/levelx/106?style=flat-square&label=) |
| [Analog Devices MSDK](https://github.com/analogdevicesinc/msdk) | [Fix MAX32657 CRC driver build](https://github.com/analogdevicesinc/msdk/pull/1665) | ![PR status](https://img.shields.io/github/pulls/detail/state/analogdevicesinc/msdk/1665?style=flat-square&label=) |
| [Raspberry Pi UI](https://github.com/raspberrypi-ui) | [pplug-power panel fix](https://github.com/raspberrypi-ui/pplug-power/pull/7); [libfm crash fix](https://github.com/raspberrypi-ui/libfm/pull/3) | Closed / ![PR status](https://img.shields.io/github/pulls/detail/state/raspberrypi-ui/libfm/3?style=flat-square&label=) |

[Read how a power-cut test exposed data-loss bugs in two flash stores](https://jizzzzz.github.io/2026/12/10/cut-the-power-at-every-flash-write.html).

## <img src="assets/icons/battery.svg" width="28" height="28" alt=""> BMS Bench

<a href="https://github.com/jizzzzz/bms-bench">
  <img alt="BMS Bench: battery discharge, rest and CC-CV charge history" src="https://raw.githubusercontent.com/jizzzzz/bms-bench/main/docs/images/dark-history.png" width="100%">
</a>

**Open-source battery monitor for Raspberry Pi.** Reads BMS chips over I²C or telemetry over UART and Bluetooth LE.

- Live battery cards, history charts, charge/discharge events and alerts.
- Estimates energy, efficiency, resistance, capacity and time-to-full.
- Records long sessions with crash recovery; includes a demo session to try without hardware.

<p>
  <a href="https://github.com/jizzzzz/bms-bench/releases/latest"><b><img src="assets/icons/download.svg" width="18" height="18" alt=""> Release</b></a> ·
  <a href="https://github.com/jizzzzz/bms-bench#readme"><b><img src="assets/icons/book.svg" width="18" height="18" alt=""> README</b></a> ·
  <a href="https://github.com/jizzzzz/bms-bench/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22"><b><img src="assets/icons/hand.svg" width="18" height="18" alt=""> Good first issues</b></a>
</p>

## <img src="assets/icons/wrench.svg" width="28" height="28" alt=""> SWD Flasher

<a href="https://github.com/jizzzzz/swd-flasher">
  <img alt="SWD Flasher: firmware, connection and flash controls with live output" src="https://raw.githubusercontent.com/jizzzzz/swd-flasher/main/docs/gui.png" width="100%">
</a>

**Flash an nRF54L15 from a Raspberry Pi's GPIO pins: three wires, no J-Link.** Desktop app and command line tool on OpenOCD.

- Flash, verify, identify, mass erase and reset, with a log for every run.
- Keeps retrying until a sleeping chip wakes, then flashes it.
- Releases the GPIO pins after every run, even after errors or Stop.

<p>
  <a href="https://github.com/jizzzzz/swd-flasher/releases/latest"><b><img src="assets/icons/download.svg" width="18" height="18" alt=""> Release</b></a> ·
  <a href="https://github.com/jizzzzz/swd-flasher#readme"><b><img src="assets/icons/book.svg" width="18" height="18" alt=""> README</b></a> ·
  <a href="https://github.com/jizzzzz/swd-flasher/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22"><b><img src="assets/icons/hand.svg" width="18" height="18" alt=""> Good first issues</b></a>
</p>

## <img src="assets/icons/plate.svg" width="28" height="28" alt=""> Restaurant Manager

<a href="https://github.com/jizzzzz/restaurant-manager">
  <img alt="Restaurant Manager: orders, bills, day closing and reports" src="https://raw.githubusercontent.com/jizzzzz/restaurant-manager/main/docs/demo.gif" width="100%">
</a>

**Offline POS, KOT, GST bills and profit reports for Indian restaurants.** Runs on Windows, Linux and Raspberry Pi with no internet or subscription.

- Dine-in, takeaway, delivery and Swiggy/Zomato orders.
- GST invoices, cash closing, profit reports and Excel export.

<p>
  <a href="https://github.com/jizzzzz/restaurant-manager/releases/latest"><b><img src="assets/icons/download.svg" width="18" height="18" alt=""> Download</b></a> ·
  <a href="https://github.com/jizzzzz/restaurant-manager#readme"><b><img src="assets/icons/book.svg" width="18" height="18" alt=""> README</b></a> ·
  <a href="https://github.com/jizzzzz/restaurant-manager/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22"><b><img src="assets/icons/hand.svg" width="18" height="18" alt=""> Good first issues</b></a>
</p>

**Want to contribute?** Every project above has tests that run without hardware, an `AGENTS.md` for people and AI coding agents, and [open issues labelled good first issue or help wanted](https://github.com/search?q=user%3Ajizzzzz+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22%2C%22help+wanted%22&type=issues) that say which files to touch and when the work is done. Hardware test reports count too.

**Tools:** C · C++ · Zephyr · PlatformIO · Python · Raspberry Pi · Linux · Windows · C# · GitHub Actions

<p align="center">
  <img alt="Profile views" src="https://komarev.com/ghpvc/?username=jizzzzz&style=flat-square&color=c51a4a&label=profile+views">
</p>
