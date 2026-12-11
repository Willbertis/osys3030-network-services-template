# LVM Storage Layout

## Physical Volume
- Device: /dev/sdb
- Capacity: 10 GB

## Volume Group
- Name: vg_storage
- Free space: Approximately 1020 MB

## Logical Volumes
| Volume | Size | Mount Point |
|---|---|---|
| lv_engineering | 6 GB | /srv/storage/engineering |
| lv_public | 3 GB | /srv/storage/public |

## Verification
- Volume group available: PASS
- Engineering volume mounted: PASS
- Samba service active: PASS
- SSSD service active: PASS
- LDAP user resolution (alice): PASS
- Alice engineers group membership: PASS
- Samba authentication as Alice: PASS
- Engineering share access over WireGuard: PASS
- File creation on Engineering volume: PASS
- File ownership verified as alice:engineers
