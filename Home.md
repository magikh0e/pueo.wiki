# Pueo

Pueo is my handheld multi-radio field tool: ESP32 firmware for the cheap
yellow display, with a CC1101 sub-GHz radio, an NRF24 on 2.4 GHz, a PN532 for
NFC and an ATGM336H for GPS, all hung off a carrier board I designed.

This wiki is the map, not the territory. Every link here points at the real
documentation, which lives in the repo under `docs/pueo/`, so there is one
copy to keep current instead of two. If something reads oddly, the file in the
repo is the source of truth.

If you have a board in your hand, start with the [user guide][ug]. If you are
building one, start with the [build guide][bg] and the [pin map][hw].

## Using it

- [Using Pueo][ug]: the menus, the SD card, the settings, and staying quiet.
- [The display stack][ui]: how the screen is driven, and why there is no UI
  toolkit under it.

## Wi-Fi

- [EAPOL capture][eapol]: catching a WPA four-way handshake, and exporting it
  for hashcat.
- [Probe-request IE fingerprinting][ie]: telling devices apart by the tags
  they put in their probe requests.

## Bluetooth

- [The sniffer][ble]: what it watches, and the three things it claims.
- [Google Fast Pair][fp]: reading the pairing beacons that phones scatter.
- [The Fast Pair probe][fpp]: CVE-2025-36911.
- [The rotating-tail detector][tf]: following a tracker that keeps changing its
  address.

## Sub-GHz and the radios

- [Reading Flipper `.sub` files][sub]: the file format, and how I parse it.
- [The jammers][jam]: what they do, and on which radios.
- [The three spoofers][spf]: and the one address none of them changes.
- [The skimmer hunter][skm]: and what it cannot see.

## Building one

- [Building a Pueo by hand][bg]: the parts, the soldering, the ten signals.
- [Bench build][bench]: testing the modules before the carrier board exists.
- [Pueo hardware][hw]: the pin map, and the GPIO 1 handover.
- [SPI bus arbitration][spi]: the shared bus, and why touch kept losing it.
- [Carrier board design notes][pcb]: the netlist, the power tree, the
  placement.
- [The owl on the lid][logo]: the enclosure and its mark.

## What the build flags were hiding

- [What `-w` was hiding][warn]
- [What `-zmuldefs` was hiding][zmul]

## Project

- [Licensing][lic]: GPL-3.0-or-later, and what that asks of the parts I
  vendored in.

[ug]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/user-guide.md
[ui]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/ui.md
[eapol]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/eapol-capture.md
[ie]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/ie-fingerprinting.md
[ble]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/ble-sniffer.md
[fp]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/fast-pair.md
[fpp]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/fast-pair-probe.md
[tf]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/tracker-follow.md
[sub]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/sub-format.md
[jam]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/jammers.md
[spf]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/spoofers.md
[skm]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/skimmer-hunter.md
[bg]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/build-guide.md
[bench]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/bench-build.md
[hw]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/hardware.md
[spi]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/spi-bus.md
[pcb]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/pcb-design.md
[logo]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/enclosure-logo.md
[warn]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/warnings.md
[zmul]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/zmuldefs.md
[lic]: https://github.com/magikh0e/pueo/blob/pueo/docs/pueo/licensing.md
