# HAVAL M6 Pro Community Firmware

This repository is for developing a compatible custom firmware for HAVAL M6 Pro vehicles with a 10-inch head unit.

## Current status

**No firmware image is included yet.** A complete, vehicle-specific firmware package and verified hardware compatibility data are required before flashing.

## Planned features

- Expanded launcher and application menu
- Wi-Fi controls in menu and quick panel
- User-selectable wallpapers
- Weather and vehicle sensor widgets
- Steering-wheel shortcut actions
- DTS/equalizer integration
- Engine, transmission oil, and other CAN-supported sensors
- Preinstalled Yandex Music, Yandex Navigator, RuStore, Android Auto, CarPlay, and online TV
- Dynamic rear-camera guide lines
- `К дилеру` factory-style restore flow

## What cannot be added in firmware

Physical RAM is hardware-defined. A firmware image cannot change 2 GB RAM into 23 GB. It can only expose or resize valid storage partitions in a compatible image.

## Required before development

1. Exact head-unit hardware model and year.
2. SOC, MCU, Android build, firmware build number, bootloader status, and partition map.
3. Factory firmware dump for the exact hardware revision.
4. CAN bus documentation or verified CAN-ID capture.
5. Verified recovery method and original backup.

Never flash an image without a vehicle-specific compatibility check and a known recovery path.

## Flashing policy

- Only official, community-verified packages may be marked flashable.
- SHA-256 hashes and release notes must accompany every package.
- A checksum-only match is not proof of hardware compatibility.
- Firmware testing must be performed on a development head unit before public release.

## Repository structure

- `docs/` — compatibility and flashing documentation
- `tools/` — validation and firmware tooling
- `overlays/` — platform overlays and APK customization sources
- `recovery/` — recovery instructions and scripts
- `releases/` — release metadata, never secrets or private keys

## Contributing

Open an issue with exact hardware data and use only legally obtained original firmware, vehicle data, and open-source components. Do not upload private keys, customer dumps, credentials, or personal information.

## Safety

Head-unit flashing can disable vehicle functions or cause boot failure. The vehicle should remain securely supported during testing, and battery voltage should be stable. This project is for research and testing by technically qualified users.
