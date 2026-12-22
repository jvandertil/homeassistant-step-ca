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
