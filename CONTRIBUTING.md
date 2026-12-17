# Contributing

## Compatibility rule

Do not submit or publish a firmware package unless it has been tested on the same exact head-unit hardware revision.

Include:

- Hardware model and year
- Android build and MCU/SOC versions
- Original firmware build
- Partition map
- Test vehicle model
- Package SHA-256
- Boot, Wi-Fi, audio, Bluetooth, camera, CAN, and recovery test results

## Code rule

Keep Android/launcher changes in documented patches and avoid committing built APKs, private signing keys, serial numbers, or customer dumps.

## CAN and sensor rule

Every CAN mapping must include a capture source, frame format, unit conversion, and verification procedure. Unsupported mappings must not be presented as working.

## Security rule

Do not add credentials or secrets. Redact VINs and other vehicle identifiers from logs and screenshots.
