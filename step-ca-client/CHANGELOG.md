# Changelog

## 2.0.0

### Breaking changes

MQTT discovery now creates a separate Home Assistant device for each
enabled certificate profile. The shared device is retired, including for
server-only installations. Entity labels no longer repeat the profile name.

After upgrading, check automations that target the old device, dashboard
references, and area assignments. Select the corresponding new device and
verify entity IDs in Home Assistant. MQTT state topics and entity unique IDs
are unchanged.

Discovery topics move from
`homeassistant/<component>/step_ca_<instance>_<profile>_<metric>/config`
to `homeassistant/<component>/step_ca_<instance>_<profile>/<metric>/config`.
Update custom broker permissions and subscriptions if needed. Allow the
app to publish to both paths during migration so it can clear tracked
retained discovery messages on the old paths.

### MQTT improvements
- Clarified configuration
- Improved connection resilience
- Improved diagnostics

## 1.1.0

This release is an update focused on bringing additional key sizes and signing algorithms in.
This depended on the Step CLI 0.31.0 release being available in the base image, which required an upgrade to Alpine 3.25.

The default key size has been increased to P-384, and rekeying has been made the default operation.
Existing installations are not affected, but encouraged to upgrade to the same defaults.
The EC, OKP, and RSA options are dependent on the default key sizes configured in the Step CLI executable.
Currently these are 256-bits, X25519, and 2048-bits respectively.

### Added:
- Support for choosing the key size
  - When updating the configuration, the new key size will be active after the next rekey.
- Support for ML-DSA signing algorithms

### Changed:
- **IMPORTANT:** Default key size changed to P-384.
- **IMPORTANT:** Default renewal method changed to 'rekey'
- Updated base image to Alpine 3.25
- Updated Step CLI to 0.31.0

## 1.0.0

### Changed:
- Updated Step CLI version to 0.30.6-r2
- Updated base image to 21.0.11

## 0.3.0-beta.1

### Added
- Renewal threshold (default 66%) is now configurable as a percentage of lifetime passed, or time to expiry (e.g 1h30m).
- Default renewal interval is now 15 minutes.
- Default key type is now ECC.
- App Armor profile has been updated.
- Recovery logic on start has been simplified, and is now skipped if current certificate is still valid.

## 0.2.0-beta.1

### Added:
- Allow issuance and renew/rekey of a separate client certificate.
- Allow configuration of a MQTT broker for additional telemetry.

## 0.1.0-beta.1
Initial release of fork.