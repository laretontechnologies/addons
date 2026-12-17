# Changelog

## 3.5.0

Tracks upstream 3.5.0.

- OpenThread Border Router stable updated to v2026.11.0 (commit 76fb21d6):
  mDNS service resolution retries fixed, mDNS subscribed on the interface
  of the request, Enhanced Route TLV in the REST API diagnostics.
- Beta updated to v2026.12.0 (commit 5b0d7319): the vendor information and
  Border Agent service name survive a factory reset, unicast IPv6
  destinations in REST API diagnostic tasks, and other fixes.
- DTR/RTS are no longer deasserted on the pty of a network-based RCP,
  which otbr-agent treats as fatal since v2026.12.0.
- Settings migration talks to the radio through aiospinel 1.3.0 and
  serialx 1.15.1 instead of universal-silabs-flasher.
- The s6 user bundle moves to `user-bundles.d`; the app builds on the
  Lareton Debian base image trixie-2026.11.0 (s6-overlay 3.2.3.2).
- Log timestamps now come from the Supervisor (`log_format: timestamp`):
  OpenThread drops its uptime prefix and the app scripts drop their own
  timestamps.

## 3.4.0

Tracks upstream 3.4.0 (covers 3.1.0 to 3.4.0).

- OpenThread Border Router stable updated to v2026.10.0 (commit cb4bdae2):
  - Routes to external networks announced by other border routers in the
    Thread network are no longer added to the host, which avoids routing
    loops and mesh congestion on networks with several border routers.
    Routes to Thread devices are not affected.
  - Channel changes (pending dataset) are confirmed with the Thread leader
    instead of being applied locally.
  - Thread 1.4 credentials sharing and local QR code generation in the web
    UI, DNS resolution for Thread devices fixed in OpenThread itself, and
    other fixes. The two local patches carried until now (REST socket
    address reuse, NAT64 IPv4 options) are included upstream and dropped.
- Beta updated to v2026.11.0 (commit 76fb21d6): mDNS resolution retry fixes
  and Enhanced Route TLV support in the REST API diagnostics.
- A network-based RCP that is unreachable no longer crashes the add-on: the
  TCP client keeps retrying and only reports ready once connected.
- OpenThread CLI calls during start-up are checked, and failures are logged
  instead of passing silently.
- The add-on now declares the `NET_RAW` network capability explicitly.
- universal-silabs-flasher updated to 0.1.3.
- Builds on the Lareton Debian base image trixie-2026.08.0.
- Not carried over: log timestamps from the Supervisor (`log_format`), which
  the Lareton Supervisor does not provide; OpenThread keeps its uptime prefix
  and the add-on scripts keep their timestamps.

## 3.0.2

- Initial Lareton port of the OpenThread Border Router add-on (upstream 3.0.2).
- Border-router identity debranded: mDNS `_meshcop._udp` vendor name is now
  "Lareton" and the service base name "Lareton OpenThread Border Router " (this
  is what the Lareton Core Thread integration matches on).
- Supervisor wire tokens moved to the Lareton names (`lareton_api`); upstream
  minimum-Core-version pin dropped (any Lareton 2.x Core satisfies it).
- Builds from the Lareton Debian base image; OTBR itself is still built from
  the pinned upstream openthread/ot-br-posix commits.
