# Keep direct device integration client-specific

- **Status:** established
- **Date:** 2026-11-21
- **Scope:** product + clients

## Context and problem statement

OpenDiving accepts dive data from original export files and, where a client can
support it, directly from a dive computer. The current iOS client communicates
with supported devices over Bluetooth and submits the resulting data through the
application interface. The web client does not provide that hardware interface.

The current client landscape has different transports, permissions,
operating-system APIs and testing approaches, so the existing allocation of
device-access responsibility is documented here.

## Decision drivers

- Device access depends on platform capabilities and user-granted permissions.
- Current imported original-data handling supports portability across clients
  and instances.
- The current application service does not depend on a particular device
  transport or client runtime.
- Existing device support does not make every client adopt the same hardware
  library.

## Considered options

1. Make direct device communication a responsibility of every client.
2. Centralize direct device communication in the application service.
3. Keep direct device communication in capable clients or tools, and use the
   application interface for import into the logbook.

## Decision outcome

Keep direct dive-computer communication client- or tool-specific. A capable
client or tool acquires the device data, retains enough original information for
the import flow, and submits it through the documented application interface.
The application service owns validation, import behavior, durable storage and
subsequent access to the resulting logbook data.

This decision does not require all future device integrations to use the same
library or client architecture. A transport-neutral device-access adapter may
be proposed later if it advances usability and interoperability. Such an adapter
would define an acquisition contract for USB, Bluetooth or other transports;
it would not decide a single hardware library, make every client support every
device, or move device transport logic into the application service.

## Consequences

### Positive

- Device-specific permissions, Bluetooth behavior and testing remain with the
  client or tool that can exercise them.
- The portable import boundary remains available to every client and instance.
- The server can evolve independently of particular device libraries.

### Negative / trade-offs

- Device support may differ between clients.
- Shared device behavior requires deliberate coordination rather than appearing
  automatically through the application service.

### Follow-up

- If more than one client or tool needs direct device support, define a separate
  proposed ADR for the device-access adapter contract, its ownership and its
  supported transports.

## Links

- [arc42 building-block view](../../05-building-block-view.md)
- [arc42 quality requirements](../../10-quality-requirements.md)
- [iOS client README](https://github.com/opendiving/opendiving-ios/blob/main/README.md)
- [API access and import/export](../../../api-access.md)