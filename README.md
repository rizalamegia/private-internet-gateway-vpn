<div align="center">

# Private Internet Gateway VPN: WireGuard and OpenVPN Client for Windows — Security Tool

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://rizalamegia.github.io/private-internet-gateway-vpn/)

[![powershell](https://img.shields.io/badge/POWERSHELL-5.1%2B-84cc16?style=for-the-badge&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/CHECKS-SUCCESS-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/CHANNEL-ACTIVE-2ea44f?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Private Internet Gateway VPN is a Windows desktop client that establishes encrypted tunnels over WireGuard and OpenVPN, routing traffic through a global node infrastructure while enforcing privacy controls locally. The application provides split tunneling, an integrated blocker for known tracking and advertising endpoints, and a no-logs operational model, with all settings configurable from a single interface. Connection establishment, protocol negotiation, and kill-switch behavior are handled within the client, and no traffic is forwarded outside the tunnel while a session is active. The client is available at no cost and targets Windows 10 and 11 on 64-bit hardware.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Dual-protocol transport** — WireGuard and OpenVPN are both supported, selectable per connection profile, with automatic fallback if one protocol is blocked on the local network.
- **Distributed node inventory** — A global set of relay endpoints across multiple regions, each reachable through the client's built-in server selector with latency-based ordering.
- **AES-256 and ChaCha20 encryption** — Traffic is encapsulated in an encrypted tunnel using modern cipher suites; handshake keys rotate on a fixed interval and are never persisted to disk.
- **Split tunneling** — Per-application routing rules allow selected processes to bypass the tunnel while all other traffic remains encapsulated, configurable from the desktop client.
- **Built-in tracker and ad domain filter** — A DNS-level blocklist intercepts requests to known tracking and advertising hosts before they leave the device, with an on/off toggle and per-list status display.
- **Kill switch enforcement** — If the tunnel drops, outbound traffic is halted at the firewall layer until the connection is restored, preventing accidental cleartext transmission.
- **DNS leak protection** — All name resolution is forced through the tunnel's resolver; the client verifies the active resolver and reports mismatches in the status panel.
- **No-logs operation** — Connection metadata is not written to persistent storage; the client retains only in-memory session state for the duration of a connection.
- **Windows-native client** — A 64-bit desktop application for Windows 10 and 11 with a system-tray control surface, startup-on-boot option, and signed binaries.
- **Connection profiles** — Named configurations store protocol, region, and routing preferences so recurring setups can be restored without reconfiguration.
- **Local diagnostics view** — Handshake timing, throughput counters, and tunnel state are exposed in the client for verification without external tooling.

## How it works

Private Internet Gateway VPN establishes an encrypted tunnel between the Windows client and a remote node before any application traffic leaves the device. The connection sequence begins with protocol negotiation: WireGuard is selected by default for its modern cryptographic primitives and minimal handshake overhead, while OpenVPN remains available as a fallback for networks that restrict UDP or require TLS-based transport. During the handshake, session keys are derived and exchanged, and all subsequent packets are encapsulated and encrypted at the network layer.

Once the tunnel is active, the client routes traffic through the selected global node, replacing the device's visible public address with the node's address. DNS queries are directed through the tunnel to prevent leakage outside the encrypted path. The routing table is adjusted so that outbound traffic defaults to the tunnel interface, and the client monitors the link for drops or renegotiation events, re-establishing the session automatically if connectivity is interrupted.

Privacy controls operate alongside the tunnel rather than replacing it. Split tunneling allows specified applications or subnets to bypass the encrypted path when local access is required, while the remaining traffic stays protected. The built-in blocker intercepts requests to known tracking and advertising domains at the DNS layer, and kill-switch logic halts outbound traffic if the tunnel collapses unexpectedly, preventing unencrypted fallback.

All cryptographic operations occur locally on the device; the client holds no persistent identifiers tied to browsing activity, and session state is discarded when the tunnel closes. Configuration profiles for individual nodes are stored locally and can be switched without restarting the client, letting the user move between regions while keeping the same privacy posture.

## Privacy

Private Internet Gateway VPN is designed around a strict data-minimization model. The client does not retain browsing history, connection logs, DNS queries, or traffic metadata after a session ends. WireGuard and OpenVPN tunnels are established directly between the local device and the selected node; no third-party analytics, telemetry, or advertising SDKs are embedded in the Windows build.

All cryptographic operations rely on the standard primitives shipped with the underlying tunnel implementations — Curve25519 for key exchange, ChaCha20-Poly1305 for WireGuard transport, and AES-256-GCM or equivalent for OpenVPN profiles. Keys are generated locally on first launch and stored in the Windows credential store, not transmitted to any external endpoint.

Configuration files, profiles, and split-tunneling rules remain on the local disk. The application does not sync settings or identifiers to a remote account system. Kill-switch enforcement and DNS-leak protection operate at the driver level and are independent of any network callback.

Network traffic is limited to the encrypted tunnel endpoint you select. The only outbound connections made by the client are to the chosen node's handshake port and, optionally, to the project's update manifest if version checking is enabled in settings. No identifiable information is attached to those requests beyond what the transport protocol inherently requires.

## FAQ

**Does the client route all traffic through the tunnel by default?**
Yes. On first launch, the full-tunnel profile is applied, which routes all IPv4 and IPv6 traffic through the encrypted interface. Split tunneling can be enabled per-application from the connection settings if selective routing is required.

**Which tunnel protocols are supported?**
WireGuard is the default and recommended protocol for throughput and latency. OpenVPN (UDP and TCP) remains available for networks that block UDP or require a fallback transport. Protocol selection is exposed in the connection panel.

**Is connection state preserved across reboots?**
The client stores its configuration locally and reconnects automatically on startup when the auto-connect option is enabled. Credentials are held in the Windows credential store rather than plaintext configuration files.

**What happens if the tunnel drops unexpectedly?**
The kill switch engages and blocks outbound traffic until the tunnel is re-established or the user explicitly disables protection. This prevents traffic from leaking outside the encrypted interface during reconnection.

**Are activity logs retained?**
No browsing or connection-activity records are written to disk. Diagnostic output is limited to local session data used for troubleshooting and is not transmitted off the device.

**How are global nodes selected?**
The client exposes a node list with latency measurements per region. Automatic selection picks the lowest-latency reachable endpoint; manual selection is available for region-specific requirements.

**Does the client support IPv6?**
Yes. IPv6 is tunneled alongside IPv4, and leak protection covers both stacks. On networks without IPv6 support, the client falls back cleanly to IPv4-only operation.

**What permissions does the installer request?**
Elevated privileges are required to install the virtual network adapter and configure firewall rules. No additional system services beyond the tunnel driver and the client helper are installed.

**How are updates delivered?**
Updates are downloaded from the project's release channel and verified before application. The client checks for new versions on launch and prompts before applying them.

**Is the client accessible at no cost?**
Yes. The is available at no cost, with all premium node access and privacy controls enabled from the first launch.

## Disclaimer

This project is provided as-is for personal, lawful use on Windows systems. It is an independent client distribution and is not affiliated with, endorsed by, or sponsored by Private Internet Access or any other VPN provider. All product names and service marks referenced remain the property of their respective owners.

Private Internet Gateway VPN establishes encrypted WireGuard and OpenVPN tunnels to third-party nodes. Encryption strength, throughput, and node availability depend on the selected endpoint, local network conditions, and the provider's infrastructure. No tool can guarantee anonymity, and a VPN does not by itself protect against malware, phishing, account compromise, or legal requests directed at the endpoint operator. Users are responsible for reviewing the provider's logging and jurisdiction policies before relying on the service for sensitive activity.

The software does not log browsing history, connection metadata, or traffic contents to local storage beyond what is required to maintain an active session. Configuration files, keys, and profiles remain on the local device and are not transmitted to the maintainers. Any telemetry is disabled by default.

Use of this software must comply with the laws and regulations of your jurisdiction and with the acceptable-use policies of the connected network. Circumventing lawful restrictions, intercepting third-party traffic, or using the tunnel to conduct unauthorized access is prohibited and outside the intended scope of this project.

The maintainers accept no liability for data loss, service interruption, legal consequences, or damages arising from use or misuse of this software. Verify checksums and release signatures before execution, and obtain builds only from the project's official distribution channel. This disclaimer is subject to change without notice.

## License

This project is released under the MIT License. The full license text is provided in the LICENSE file distributed with the source. Permission is granted, without charge, to any person obtaining a copy of this software and associated documentation files, to deal in the software without restriction, including the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software, subject to the conditions stated in the license text. The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use. The license applies to the source code and documentation contained in this repository. Any bundled third-party components remain under their respective licenses, which are listed in the NOTICE file. Use of this project does not grant rights to the Private Internet Access name, logo, or other trademarks; those remain the property of their respective owners.