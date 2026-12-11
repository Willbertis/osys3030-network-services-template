# WireGuard VPN

## Configuration
- Interface: wg0
- Server address: 10.100.0.1/24
- Client address: 10.100.0.2/32
- Listening port: UDP 51820
- Encryption and public key authentication.
- UFW permits WireGuard connections.
- Forwarding configured between wg0 and ens19.

## Security
Private keys and any preshared keys are redacted
from the repository.

## Verification
- WireGuard service active: PASS
- wg0 interface available: PASS
- UDP port 51820 listening: PASS
- Previous successful handshake: PASS
- Previous data transfer: PASS
- Current end-to-end client connection: PASS
- School Windows client: 10.100.0.2/32
- Home Windows VM: 10.100.0.3/32
- Live WireGuard handshake: PASS
- Encrypted client connectivity: PASS
- Engineering Samba access over WireGuard: PASS
