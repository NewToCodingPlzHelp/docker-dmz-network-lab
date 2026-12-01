# Docker Segmented DMZ Network Lab

A locally hosted, dual-subnet network lab built with Docker Compose to demonstrate DMZ segmentation, reverse proxying, TLS termination, rate limiting, and live packet inspection.

## Architecture

```text
[External / Host]
       │  HTTPS (443) / HTTP -> 301 Redirect (80)
       ▼
┌────────────────────────── dmz_net (172.20.0.0/24) ──────────────────────────┐
│  [Nginx Reverse Proxy]  <── tapped by ──  [netshoot Sensor (tcpdump)]       │
└────────────────────────────────────┬────────────────────────────────────────┘
                                     │  Decrypted HTTP (80)
┌──────────────────── internal_net (172.21.0.0/24, internal: true) ───────────┐
│  [Web App (nginxdemos/hello)]            [PostgreSQL DB (No external ports)]│
└─────────────────────────────────────────────────────────────────────────────┘
```

## Security Controls Implemented
- **Network Segmentation:** Isolated `dmz_net` (`172.20.0.0/24`) from `internal_net` (`172.21.0.0/24`) using `internal: true` to strip outbound internet routing from backend services.
- **Dual-Homed Reverse Proxy:** Nginx acts as the sole bridge between subnets, enforcing HTTP-to-HTTPS (`301`) redirection and TLS termination using self-signed OpenSSL certificates.
- **Rate Limiting:** Configured `limit_req_zone` (`2r/s`, `burst=5`) returning `HTTP 429 Too Many Requests` to mitigate request floods.
- **Passive Traffic Inspection:** Attached `nicolaka/netshoot` to the proxy's network namespace to capture and verify TLS termination in Wireshark.

## Quick Start

```powershell
# 1. Generate self-signed TLS certificates
mkdir certs -Force
docker run --rm -v "${PWD}\certs:/certs" alpine/openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /certs/server.key -out /certs/server.crt -subj "/CN=localhost"

# 2. Launch the stack
docker compose up -d
```

## Verification & Red-Team Results
- **Database Isolation:** `Test-NetConnection localhost -Port 5432` returned `TcpTestSucceeded: False`; outbound `ping 8.8.8.8` from `db` failed with `Network unreachable`.
- **Rate Limiting:** 10 rapid HTTPS requests via `curl.exe` returned `HTTP 200` within burst threshold, then blocked excess requests with `HTTP 429`.
- **DMZ Reconnaissance (`nmap`):**
  - `nmap -Pn -F 172.20.0.2` exposed only `80/tcp` and `443/tcp` (98 closed ports).
  - `nmap -sn -T4 172.21.0.2-10` from `dmz_net` returned `0 hosts up`.
- **TLS Termination (Wireshark):** Verified encrypted `TLSv1.3` Application Data on `172.20.0.x` (port `443`) and decrypted plaintext `GET /?secret=MyLabPassword123` on `172.21.0.x` (port `80`).

### Evidence
![Encrypted DMZ TLS Traffic](screenshots/tls-encrypted.png)
![Decrypted Internal HTTP Traffic](screenshots/http-decrypted.png)