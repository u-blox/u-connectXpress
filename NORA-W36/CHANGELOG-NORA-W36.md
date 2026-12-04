# Changelog
All notable changes to the u-connectXpress software relevant for `NORA-W36` will be documented in this file. For added or changed AT commands see at_commands_changes.md
This includes new features, behavior changes, bug fixes, and known limitations that may impact users.
For a detailed list of added or changed AT commands see at_commands_changes.md
This project adheres to Semantic Versioning (MAJOR.MINOR.PATCH).

# [3.6.0] - 2026-12-04
### Improvements

- Wi-Fi: Added EAP-TTLS station authentication with MSCHAPv2 and PAP inner methods
  over TLS 1.2, configurable with `AT+UWSSET`.
- HTTP: Added automatic redirect following with absolute and relative `Location` headers,
HTTPS support, a five-hop limit, switching to GET where required, and dropping user headers
on cross-origin redirects.
- HTTP: Added `AT+UHTCFRE` command to control redirect following globally, with persistence
through `AT&W`.
- Wi-Fi: The access point SSID can be hidden with the new optional `<hidden_ssid>` parameter of
  `AT+UWAPCP`.
- Bluetooth: Added `AT+UBTFPK` command to use a fixed passkey (0-999999) for BLE pairing
  instead of a random one, for devices that cannot display a passkey. The setting can be stored
  with `AT&W`. In fixed mode, `+UEBTUPD` is not sent and the passkey is never returned. (UCS_DEV_2-1739)
- Wi-Fi: The access point address can be read with `AT+USYLA=2`, and a custom one can be set
  with `AT+USYLA=2,<address>`.

### Changed behavior
- HTTP: 301, 302, 303, 307 and 308 redirects are now followed by default. Use `AT+UHTCFRE=0` to
receive the redirect response instead.
- HTTP: `AT+UHTCRHAF` now reports errors when a header field cannot be added.
- Wi-Fi: The `AT+UWAPCP?` read response has an added `<hidden_ssid>` parameter.
- Wi-Fi: AP activation `AT+UWAPA` now requires a nonempty SSID. `AT+UWAPCP` accepts SSIDs of 1-32
bytes and rejects empty values.
- Wi-Fi: The access point now uses its own address, the station address + 1, as documented in
the system integration manual. It used the station address before. (UCS2-1726)
- Diagnostics: The `+UEDGI` iperf text output is removed; use the new `+UEDGIC` summary event
instead. `AT+UDGI` no longer supports UDP client and bidirectional tests.
- Bluetooth: `AT+UBTP` no longer activates the persistent link before `AT+UBTC` or a restart.

### Fixed
- HTTP: Overlong host names are now rejected instead of writing beyond the host name buffer.
- HTTP: Maximum-length request paths and custom header fields were not null-terminated.
- HTTP: Status-line and response-header parsing could read beyond the received data.
- HTTP: Malformed or overflowing chunk sizes are now rejected.
- HTTP: Short or empty chunks could cause an out-of-bounds read when debug logging was enabled.
- HTTP: Negative, overflowing or malformed response `Content-Length` values are now treated as an unknown body length.
- HTTP: Fixed errors when reusing a custom request header across requests.
- HTTP: Request header field names are now matched case-insensitively.
- HTTP: Fixed requests hanging when socket writes stall.
- HTTP: A successful connection could be reported as a timeout.
- HTTP: Fixed invalid byte counts and response output when reading response headers fails
(`AT+UHTCGH`).
- HTTP: Fixed `ERROR` and a module restart with an assert when a binary request
(`AT+UHTCRPOB`, `AT+UHTCRPUB`) took more than 5 s to connect (UCS2-1758).
- SPS: An SPS link could not be connected again after the remote central was reset while
data was being sent, until the module was restarted. (UCS2-1748)
- Power: Fixed increased power consumption during sleep introduced in version 3.5.0.
- Power: With power save level 1 (`AT+UPMPSL`), Wi-Fi station connections could fail, and the
module could then hang until the watchdog restarted it.
- Wi-Fi: Enterprise connections could occasionally hang for 60 s and then fail.
- Wi-Fi: A connection could fail with `+UEWLD` reason 30 when the access point temporarily
rejected the module, for example right after a module reset.
- Wi-Fi: After roaming, a lost connection was only reconnected to the same access point.
- Wi-Fi: A failed roaming switch sent neither `+UEWSRSC` nor `+UEWSRSF`.
- Socket: `AT+USOL` on the port of a recently closed connection returned ERROR for about two
minutes.
- Socket: TLS writes and HTTPS uploads could fail on a congested connection.
- Socket: Leaving transparent mode while data was being received could lose data or restart the
module with an assert.
- Socket: Repeated transparent mode sessions could use up the receive buffers, so incoming data
stopped.
- HTTP: After a connection timeout, the next request failed because it reused the unconnected
socket.
- HTTP: A failed connection or TLS handshake returned `ERROR` only after 10 s.
- SPS: Reading data in buffered mode (`AT+USPSRB`, `AT+USPSRS`) could restart the module with an
assert, and `+UESPSDA` could stop being sent.
- Bluetooth: Starting and stopping background discovery (`AT+UBTBGD`) could crash the module.
- Bluetooth: Discovery without duplicates (`AT+UBTD`, `AT+UBTBGD`) could report the same device
more than once.
- Bluetooth: While all three central connections were in use, a remote central could not connect
to the module.

### Known limitations
- Wi-Fi: Crash may occur when AP is brought down while station is associating (UCS_DEV_2-595)
- Network: TCP “No Delay” feature reduces throughput (UCS_DEV_2-833)
- Bluetooth: GATT read/write with authentication fails if bond not pre-established (UCS_DEV_2-851)
- System: Partial escape sequence never timeout. If you, in transparent mode, send a message that contains part of the escape sequence for leaving transparent mode, such as ++, this will not be transmitted to peer until yet another character is sent. (UCS_DEV_2-1490)
- SPS: Some SPS data sent in persistent mode will be lost when remote disconnects. Data sent over a persistent SPS link after the remote device stops acking BLE data until local device receives a BLE disconnect will be  lost. The window of lost data will be the BLE supervision timeout if for example the remote device is reset. (UCS_DEV_2-1487)
- Bluetooth: The longest advertisement data for extended advertisement is limited to 226 bytes. (UCS_DEV_2-1471)
- Bluetooth: Only one advertisement can be activated at the same time (UCS_DEV_2-1470)
- Security: TLS extension SNI (Server Name Identification) is not supported for EAP-TLS (UCS_DEV_2-1543)
- Serial: UART baudrate 38400 bps not working (UCS_DEV_2-1622)
- HTTP: Redirects from HTTPS to HTTP are not followed.
- HTTP: Redirects are not followed when a raw custom header (`AT+UHTCRHCS`) is set.


---

# [3.5.0] - 2026-10-13
### Improvements
- HTTP: `AT+UHTCGBB` now supports reading up to 2048 bytes per call, greatly improving HTTP download throughput (UCS2-1700)
- Power: `AT+UPMS` light sleep mode that keeps Wi-Fi connections and supports baudrates above 115200. Wake up with the WAKE_UP pin or UART. Requires Bluetooth to be disabled (`AT+UBTM=0`) (UCS2-1462)
- System: The Host Wakeup pin can be set to indicate the transparent-mode connection status with `AT+USYHWP`.
- MDNS: Added automatic name conflict handling with the unsolicited event `+UEMDCD:<conflict_type>,<previous_name>,<new_name>`, reporting the conflict type and the old and new names after automatic renaming.
- Socket: Erroneous comma sign before binary header removed for `+UESODB` and `+UESODBF` (UCS2-1722)

### Changed behavior
- HTTP: `AT+UHTCTLS` alone now decides whether TLS is enabled for a HTTP session.

### Fixed
- Network: UDP port 5353 was bound at startup even when unused (UCS_DEV_2-1704)
- Network: Corrected NTP mode behavior and preserved updated system time across reboot
- HTTP: A response header larger than the read window could be parsed wrongly, running on into the body. This hit, for example, servers sending large Content-Security-Policy headers.
- HTTP: A custom request header was not null-terminated
- HTTP: A remote socket close could make the next request in a completed session fail
- Socket: A TLS transparent read could stall or trigger a watchdog reset (UCS2-1699).
- Socket: A socket close could deadlock under heavy load.
- Socket: A failed non-blocking connect could hang forever.
- Socket: When UDP socket buffers run out (`ENOBUFS`), the send is retried instead of dropping data.
- System: At high socket throughput, URCs could come out cut in half (for example `+UESODS`), resulting in lost payload bytes on the host
- SPS: A client with flow control now waits for the server's credit notification.
- SPS: Fixed an assert when a disconnect happens while the credit timer runs.
- SPS: Fixed an overflow in the credit calculation.
- Bluetooth: An MTU exchange that arrived early could leave SPS at MTU 23, which lowered throughput.
- Bluetooth: Fixed a race while ATT was being torn down
- UART: Fixed rare data corruption at baudrates <= 115200

### Known limitations
- Wi-Fi: Crash may occur when AP is brought down while station is associating (UCS_DEV_2-595)
- Network: TCP “No Delay” feature reduces throughput (UCS_DEV_2-833)
- Bluetooth: GATT read/write with authentication fails if bond not pre-established (UCS_DEV_2-851)
- System: Partial escape sequence never timeout. If you, in transparent mode, send a message that contains part of the escape sequence for leaving transparent mode, such as ++, this will not be transmitted to peer until yet another character is sent. (UCS_DEV_2-1490)
- SPS: Some SPS data sent in persistent mode will be lost when remote disconnects. Data sent over a persistent SPS link after the remote device stops acking BLE data until local device receives a BLE disconnect will be  lost. The window of lost data will be the BLE supervision timeout if for example the remote device is reset. (UCS_DEV_2-1487)
- Bluetooth: The longest advertisement data for extended advertisement is limited to 226 bytes. (UCS_DEV_2-1471)
- Bluetooth: Only one advertisement can be activated at the same time (UCS_DEV_2-1470)
- Security: TLS extension SNI (Server Name Identification) is not supported for EAP-TLS (UCS_DEV_2-1543)
- Serial: UART baudrate 38400 bps not working (UCS_DEV_2-1622)

---

# [3.4.1] - 2026-05-27
### Improvements
### Changed behavior
### Fixed
- Wi-Fi Station: Static IP configuration not saved (UCS_DEV_2-1673)

### Known limitations
- Wi-Fi: Crash may occur when AP is brought down while station is associating (UCS_DEV_2-595)
- Network: TCP “No Delay” feature reduces throughput (UCS_DEV_2-833)
- Bluetooth: GATT read/write with authentication fails if bond not pre-established (UCS_DEV_2-851)
- System: Partial escape sequence never timeout. If you, in transparent mode, send a message that contains part of the escape sequence for leaving transparent mode, such as ++, this will not be transmitted to peer until yet another character is sent. (UCS_DEV_2-1490)
- SPS: Some SPS data sent in persistent mode will be lost when remote disconnects. Data sent over a persistent SPS link after the remote device stops acking BLE data until local device receives a BLE disconnect will be  lost. The window of lost data will be the BLE supervision timeout if for example the remote device is reset. (UCS_DEV_2-1487)
- Bluetooth: The longest advertisement data for extended advertisement is limited to 226 bytes. (UCS_DEV_2-1471)
- Bluetooth: Only one advertisement can be activated at the same time (UCS_DEV_2-1470)
- Security: TLS extension SNI (Server Name Identification) is not supported for EAP-TLS (UCS_DEV_2-1543)
- Serial: UART baudrate 38400 bps not working (UCS_DEV_2-1622)

---
# [3.4.0] - 2026-04-24
### Improvements
- Bluetooth: Added AT+UBTDFD to enable filtering of incoming advertisement packets (UCS_DEV_2-1626)
- Wi-Fi: Default SSID removed for both Station and Access Point (UCS_DEV_2-1573)
- Wi-Fi: Default authentication mode changed from OPEN to WPA2 (UCS_DEV_2-1573)
- Socket: All binary read/write commands now support up to 1460 bytes (UCS_DEV_2-901)
- Wi-Fi AP: Added AT+UWAPIP and AT+UWAPIPS to support using static IP (UCS_DEV_2-1591)
- Bluetooth: Return identity address for privacy peers (UCS_DEV_2-1351)
- Bluetooth: Added non-connectable advertisement support in AT+UBTADL (UCS_DEV_2-1149)
- MDNS: Added mDNS responder support with new commands `AT+UMDE`, `AT+UMDHN`, `AT+UMDSA`, `AT+UMDSR`, `AT+UMDSL`, `AT+UMDTRA`, `AT+UMDTRR`, `AT+UMDTRL` and `AT+UMDTRC` (UCS_DEV_2-1647)
### Changed behavior
- Wi-Fi: Security needs to be configured before Access Point Activate/Station Connect (UCS_DEV_2-1573)
- Bluetooth: Peripheral will now send Security Request when re-connecting to a bonded central, suggesting to initialize encryption (UCS_DEV_2-1625).
- Bluetooth: Always bond with the highest possible security mode, even if AT+UBTBSM set a lower minimum (UCS_DEV_2-1530)
- Bluetooth: Reject unauthenticated pairing when a bond already exists to protect against MITM attacks (UCS_DEV_2-1598)
### Fixed
- Socket: Using AT+USOWB on UDP sockets could result in packet fragmentation (UCS_DEV_2-914)
- Bluetooth: Gatt descriptors added using AT command linked to wrong characteristic (UCS_DEV_2-1624)
- Wi-Fi AP: DHCP server fails to handle DHCP requests larger than 548 bytes (UCS_DEV_2-1627)
### Known limitations
- Wi-Fi: Crash may occur when AP is brought down while station is associating (UCS_DEV_2-595)
- Network: TCP “No Delay” feature reduces throughput (UCS_DEV_2-833)
- Bluetooth: GATT read/write with authentication fails if bond not pre-established (UCS_DEV_2-851)
- System: Partial escape sequence never timeout. If you, in transparent mode, send a message that contains part of the escape sequence for leaving transparent mode, such as ++, this will not be transmitted to peer until yet another character is sent. (UCS_DEV_2-1490)
- SPS: Some SPS data sent in persistent mode will be lost when remote disconnects. Data sent over a persistent SPS link after the remote device stops acking BLE data until local device receives a BLE disconnect will be  lost. The window of lost data will be the BLE supervision timeout if for example the remote device is reset. (UCS_DEV_2-1487)
- Bluetooth: The longest advertisement data for extended advertisement is limited to 226 bytes. (UCS_DEV_2-1471)
- Bluetooth: Only one advertisement can be activated at the same time (UCS_DEV_2-1470)
- Security: TLS extension SNI (Server Name Identification) is not supported for EAP-TLS (UCS_DEV_2-1543)
- Serial: UART baudrate 38400 bps not working (UCS_DEV_2-1622)



---

# [3.2.0] - 2025-12-19
### Improvements
- MQTT: Added `+UEMQDD` when incoming data is dropped (UCS_DEV_2-1554)
- MQTT: Added `+UEMQSC` when subscribe/unsubscribe is completed (UCS_DEV_2-1554)
- Socket: Added `AT+USOSTS` and `AT+USOSTB` for UDP send to (UCS_DEV_2-624)
- Socket: Added `AT+USORFB` for UDP binary receive from
- Socket: Added UDP broadcast socket option (UCS_DEV_2-1338)
- Bluetooth: Added `AT+UBTSS2` command to configure automatic connection to directed advertisements during scanning (UCS_DEV_2-1327)
- Bluetooth: Added new AT command for setting max output power `AT+UBTMOP` (UCS_DEV_2-1074)
- Wi-Fi: Added new AT command for setting max output power `AT+UWMOP` (UCS_DEV_2-1070)

### Changed behavior
- MQTT: Only one outstanding command, connect, disconnect, subscribe, or publish allowed at a time. Waiting for the corresponding URC required before issuing the next command  (UCS_DEV_2-1554)
- Bluetooth: Max number of bonded devices set to 20, oldest one dropped if a new bond is initiated when full  (UCS_DEV_2-1553)
- Bluetooth: `AT+UBTBGD` (Background Discovery) now supports configurable discovery type, mode, and output events parameters, enabling true background scanning instead of just directed advertisement connection (UCS_DEV_2-1327)
- Socket: `AT+USORF` renamed to `AT+USORFS`. `AT+USORF` will still work but is now obsolete and will be removed in a future release.

### Fixed
- Socket: Reentering transparent mode may fail (UCS_DEV_2-1568)
- Bluetooth: Fixed issue where a directed advertisement could not be restarted after being stopped (UCS_DEV_2-1467)
- Socket: Calling AT+USOL without the port parameter caused a crash
- System: Missing OK for AT+CPWROFF command when AT echo is turned off (UCS_DEV_2-1569)

### Known limitations
- Wi-Fi: Crash may occur when AP is brought down while station is associating (UCS_DEV_2-595)
- Network: TCP “No Delay” feature reduces throughput (UCS_DEV_2-833)
- Bluetooth: GATT read/write with authentication fails if bond not pre-established (UCS_DEV_2-851)
- System: Partial escape sequence never timeout. If you, in transparent mode, send a message that contains part of the escape sequence for leaving transparent mode, such as ++, this will not be transmitted to peer until yet another character is sent. (UCS_DEV_2-1490)
- SPS: Some SPS data sent in persistent mode will be lost when remote disconnects. Data sent over a persistent SPS link after the remote device stops acking BLE data until local device receives a BLE disconnect will be  lost. The window of lost data will be the BLE supervision timeout if for example the remote device is reset. (UCS_DEV_2-1487)
- Bluetooth: The longest advertisement data for extended advertisement is limited to 226 bytes. (UCS_DEV_2-1471)
- Bluetooth: Only one advertisement can be activated at the same time (UCS_DEV_2-1470)
- Security: TLS extension SNI (Server Name Identification) is not supported for EAP-TLS (UCS_DEV_2-1543)


---

# [3.1.0] - 2025-09-26
### Improvements
- Bluetooth: Support up to 23 characteristics with notification, indication (UCS_DEV_2-1529)
- Security: Support for TLS 1.3 added
- Security: Mbed TLS upgraded to version 3.6.4
    Note! Server Name Identification is now enforced by default during Server Authentication, even for TLS 1.2. This may cause problems if using an old certificate without the server name included. See AT+USETE0 for how to turn this off.
- MQTT: `AT+UMQRB` MQTT Read Binary now supports reading up to 5000 bytes (UCS_DEV_2-1460)

### Fixed
- HTTP client: Get Body feature not working with TLS and string mode (UCS_DEV_2-1509)
- HTTP client: Fixed POST truncation between requests by resetting contentLength after request completion (UCS_DEV_2-1524)
- Bluetooth: Crash if >8 characteristics used on one GATT service (UCS_DEV_2-1468)
- System: Escape sequence not working after AT+USYUS (UCS_DEV_2-1469)
- System: Escape sequence (+++) leaks as payload (UCS_DEV_2-1489)

### Known limitations
- Wi-Fi: Crash may occur when AP is brought down while station is associating (UCS_DEV_2-595)
- Network: TCP “No Delay” feature reduces throughput (UCS_DEV_2-833)
- Bluetooth: GATT read/write with authentication fails if bond not pre-established (UCS_DEV_2-851)
- System: Partial escape sequence never timeout. If you, in transparent mode, send a message that contains part of the escape sequence for leaving transparent mode, such as ++, this will not be transmitted to peer until yet another character is sent. (UCS_DEV_2-1490)
- SPS: Some SPS data sent in persistent mode will be lost when remote disconnects. Data sent over a persistent SPS link after the remote device stops acking BLE data until local device receives a BLE disconnect will be  lost. The window of lost data will be the BLE supervision timeout if for example the remote device is reset. (UCS_DEV_2-1487)
- Bluetooth: The longest advertisement data for extended advertisement is limited to 226 bytes. (UCS_DEV_2-1471)
- Bluetooth: Only one advertisement can be activated at the same time (UCS_DEV_2-1470)
- Security: TLS extension SNI (Server Name Identification) is not supported for EAP-TLS (UCS_DEV_2-1543)

---

## [3.0.0] - 2025-06-27
### Improvements
- Application: Added HTTP client (UCS_DEV_2-393)
- Network: Added `AT+USOB` (Socket Bind) command (UCS_DEV_2-1353)
- Network: Added support for Persistent Socket in `AT+USOL` and `AT+USOB` (UCS_DEV_2-1333)
- Network: Added SNTP support (UCS_DEV_2-1356)
- Security: Added `AT+USECD` (Security Certificates Details) command (UCS_DEV_2-1357)
- Wi-Fi: Added `AT+UWCL` (Wi-Fi Channel List) command (UCS_DEV_2-1177)

### Changed behavior
- Network: `AT+USOL` (Socket Listen) split into `AT+USOL` and `AT+USOB` (UCS_DEV_2-1419)
- Network: Changed response to `AT+USOPL?` (Socket Persistent List) (UCS_DEV_2-1363)
- Wi-Fi: Added more domains in `AT+UWRD` (Wi-Fi Regulatory Domains) (UCS_DEV_2-1206)
- Bluetooth: Renamed advertise commands:
  - `AT+UBTA` → `AT+UBTAL` (Legacy Enable)
  - `AT+UBTAD` → `AT+UBTADL` (Legacy Data)
  - `AT+UBTDA` → `AT+UBTAD` (Directed Advertisement)

### Fixed
- Bluetooth: Encryption not used when reconnecting to bonded device (UCS_DEV_2-1417)
- Application: Memory leak during MQTT publish (UCS_DEV_2-1429)
- Security: EAP-TLS connection failed with certificates >2048 bytes (UCS_DEV_2-812)
- Wi-Fi: Adaptivity not enabled (UCS_DEV_2-1330)
- Application: `AT+UMQPS` and `AT+UMQPB` returned OK too early (UCS_DEV_2-1362)
- Bluetooth: Module crash during SPS data transmission in buffered receive mode with `AT+USPSRM`(UCS_DEV_2-1347)
- Bluetooth: Missing support for SPS write without response and notification (UCS_DEV_2-1336)
- Wi-Fi: Wrong `authentication_suites` shown for EAP in scan results (UCS_DEV_2-1461)

### Known limitations
- Wi-Fi: Crash may occur when AP is brought down while station is associating (UCS_DEV_2-595)
- Network: TCP “No Delay” feature reduces throughput (UCS_DEV_2-833)
- Bluetooth: GATT read/write with authentication fails if bond not pre-established (UCS_DEV_2-851)
- Bluetooth: Crash if >8 characteristics used on one GATT service (UCS_DEV_2-1468)

---

## [2.0.0] - 2024-12-17
### Improvements
- Wi-Fi: Roaming settings `AT+UWSROS` can be changed without reboot.
- Bluetooth: AT+UBTB disconnects the ACL connection after the bonding procedure is completed. If the ACL connection was established before the bonding procedure it will not be disconnected.
- Application: Added optional parameter to set Identity during EAP-TLS authentication in `AT+UWSSE` command.
- Application: Added support for backslash escape codes for special characters.
- Application: Added support for persistent UDP sockets in `AT+USOP` and `AT+USOPCR`.
- Application: Increased max simultaneous sockets from 3 → 6.

### Fixed
- Connection issue against some servers due to TLS handshake failure. (UCS_DEV_2-1111)
- Reset when sending LE notify/indicate to unsupported characteristic (UCS_DEV_2-1142)
- Strings without quotes wrongly accepted (UCS_DEV_2-1152)
- Incorrect `OK` response on exit from transparent mode (UCS_DEV_2-1187)
- AT+UTMP prevented entering command mode with escape sequence (UCS_DEV_2-1195)
- Baudrates higher than 115200 (AT+USYUS) and auto sleep (AT+UPMPSL=1) can be configured even if it is not a supported combination. This results in problems waking up from sleep mode (UCS_DEV_2-1196)
- Reset when using TCP (UCS_DEV_2-1200)
- Wi-Fi network down (+UEWSND) sometimes arrives before link down (+UEWLD) (UCS_DEV_2-1223)

### Known limitations
- Wi-Fi: Crash may occur when AP is brought down while station is associating (UCS_DEV_2-595)
- Security: EAP-TLS fails with certificates >2048 bytes (UCS_DEV_2-812)
- Network: TCP “No Delay” feature reduces throughput (UCS_DEV_2-833)
- Bluetooth: GATT read/write with authentication fails if bond not pre-established (UCS_DEV_2-851)

### Changed behavior
- All AT string parameters must now be enclosed in quotation marks.

---

## [1.2.0] - 2024-10-18
### Improvements
- Wi-Fi: Roaming between Wi-Fi access points based-on Received Signal Strength Indicator, RSSI.
- Application: Auto sleep mode for optimizing consumption depending on configuration and activity.

### Fixed
- Could accept unauthenticated bonding even when configured to demand authenticated bonding (UCS_DEV_2-1067)
- Ping fails if sent both from the module and to the module at the same time (UCS_DEV_2-1075)
- Wi-Fi station could end up with the wrong color LED if disconnect was sent during an ongoing connection attempt (UCS_DEV_2-1133)
- Throughput reduced over time when sending data in one direction over a TCP socket (UCS_DEV_2-1127)
- Module crashes during automatic reconnect to a Wi-Fi Access Point (UCS_DEV_2-1130)

### Known limitations
- Wi-Fi: Crash may occur when AP is brought down while station is associating (UCS_DEV_2-595)
- Security: EAP-TLS fails with certificates >2048 bytes (UCS_DEV_2-812)
- Network: TCP “No Delay” feature reduces throughput (UCS_DEV_2-833)
- Bluetooth: GATT read/write with authentication fails if bond not pre-established (UCS_DEV_2-851)
- Connection issue against some servers due to TLS handshake failure. (UCS_DEV_2-1111)

### Changed behavior

---

## [1.0.0] - 2024-05-15
### Improvements
- NORA-W36 introduced
### Known limitations
- Wi-Fi: Crash may occur when AP is brought down while station is associating (UCS_DEV_2-595)
- Security: EAP-TLS fails with certificates >2048 bytes (UCS_DEV_2-812)
- Network: TCP “No Delay” feature reduces throughput (UCS_DEV_2-833)
- Bluetooth: GATT read/write with authentication fails if bond not pre-established (UCS_DEV_2-851)
