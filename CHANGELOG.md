# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.8] - 2026-12-08

### Changed

- Trademark notice for Ajax (no logo on the cover)

## [0.1.7] - 2026-12-02

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.6] - 2026-11-20

### Fixed

- A hub that reports while its device was not added in Gladys (typically after a change of account number: a new number is a new device) is named in the status and the logs (once, then once an hour at most) with the step to take: add it from the Discovery tab; the status is refreshed at the first message and when a device is created, updated or deleted. A device left in Gladys for an account no longer configured is reported too (status note, logs, status button) so the user deletes it.
- After a restart of Gladys (which keeps the connection status in memory only), the integration sends its status again at the reconnection; status requests go out one at a time, in order, at most one waiting its turn (it is computed when it goes, so the last state is the one shown), and nothing on the message path waits for them: a slow or failing Gladys API never delays a scene event.
- An account refused for its leading zeros (`012` sent, `0012` configured) gets a hint: numbers are compared as sent.

## [0.1.5] - 2026-11-19

### Fixed

- A hub refused for its account (000 when its object number is empty) now gets the account received and the exact steps in the logs and the status; the other refusals are logged too, each at most once an hour while it goes on.

## [0.1.4] - 2026-11-03

### Changed

- Integration SDK 0.16 (no change for the devices).

## [0.1.3] - 2026-10-23

## [0.1.2] - 2026-10-17

### Added

- LICENSE file (Apache-2.0, as declared in package.json), also copied into the
  image.

### Security

- The private channel between the receiver and the main container (port 7778)
  no longer sends its token in clear: both sides prove they know it with a
  mutual HMAC-SHA256 challenge-response on fresh 16-byte nonces, and the main
  container accepts nothing before the receiver has proved it. A fake receiver
  is refused, a recorded handshake cannot be replayed, and an empty secret
  never connects.
- Every line the receiver sends after the handshake carries a sequence number
  and an HMAC-SHA256 with a per-connection key derived from the nonces: an
  event injected, altered, replayed or reordered on the private network drops
  the connection instead of reaching Gladys. The content stays readable on the
  private network (integrity, not confidentiality).
- The receiver env gains `CHANNEL_PROTOCOL=2`, so a receiver still running the
  old image is recreated on the first start. The token stays in `/data`:
  nothing to reconfigure.

## [0.1.1] - 2026-10-16

### Added

- Ajax Systems alarms locally, over SIA DC-09: Gladys is the monitoring
  station of the hub, which sends its events straight to Gladys without the
  Ajax cloud.
- A `sia-receiver` sub-container (same image) publishing the SIA port in TCP
  and UDP; the configuration screen shows the address and port to enter in
  the Ajax app. It acknowledges the messages (ACK, NAK with its time, DUH),
  checks the CRC, the account, the encryption (AES-128, -192 or -256, key as
  text or hexadecimal) and the clock (60 s by default), and keeps the
  messages while the integration restarts.
- SIA-DCS and ADM-CID (Contact ID) messages, link tests (`NULL`, `RP`).
- One device per account (several hubs possible): mode (disarmed, armed,
  night mode, groups armed), alarm in progress, tamper, low battery, mains
  power, devices connected, hub reporting, armed groups and last event, in
  French or English.
- Supervision: a hub silent for two periodic tests is shown as such.
- Scene triggers "Ajax alarm", "Ajax arming changed", "Ajax fault", "Ajax
  alarm or fault over" and "Any Ajax event", with a hub filter.
- "Show the receiver status" and "Clear the alarm and fault memory" buttons.
- The state learned from the events is kept across restarts.

[Unreleased]: https://github.com/LM1LC3N7/gladys-ajax/compare/v0.1.8...HEAD
[0.1.8]: https://github.com/LM1LC3N7/gladys-ajax/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/LM1LC3N7/gladys-ajax/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/LM1LC3N7/gladys-ajax/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/LM1LC3N7/gladys-ajax/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/LM1LC3N7/gladys-ajax/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-ajax/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-ajax/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-ajax/releases/tag/v0.1.1
