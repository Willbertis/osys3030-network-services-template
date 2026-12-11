# Network Observability

## SNMPv3
- Listening port: UDP 161
- Listening addresses: 127.0.0.1 and 10.101.0.250
- Authentication and encryption required.
- Read-only monitoring access.
- Authentication credentials excluded from repository.

## Rsyslog
- Listening ports: TCP and UDP 514
- Centralized collection of remote system logs.
- Remote logs organized by hostname and program.
- Storage: /var/log/remote/
- SSH events collected.
- Log file permissions: 0640

## Verification
- SNMP service active: PASS
- SNMP port 161 listening: PASS
- Rsyslog service active: PASS
- Rsyslog port 514 listening: PASS
- SNMPv3 authenticated query: PASS (localhost)
- Local system logging: PASS
- TCP syslog collection: PASS (server-side network test)
- Remote client log forwarding: Not independently tested
