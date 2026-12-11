# Nginx Web Services

## Configuration
- web.innovate.lab: HTTP (80) and HTTPS (443)
- app.innovate.lab: HTTP (8080)
- Separate document roots and log files.

## TLS
- Self-signed certificate valid for 365 days.
- TLSv1.2 and TLSv1.3 enabled.
- Private key permissions set to 600.
- UFW permits HTTPS traffic on ens19.
- TLS private key excluded from the repository.

## Verification
- Nginx service: PASS
- Configuration syntax: PASS
- HTTP listener: PASS
- HTTPS listener: PASS
- Local HTTPS certificate validation: PASS
- HTTPS response: 200 OK
