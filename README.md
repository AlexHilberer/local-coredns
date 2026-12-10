# local-coredns

Local DNS for a single-host homelab, based on [CoreDNS](https://coredns.io/). It answers the service names under `hilberer.dev` from a hosts file and forwards everything else to public resolvers, so the homelab names work on the local network without any public DNS records.

## How it works

- `Corefile` has two server blocks:
  - `.` resolves names from the `hosts` file first (`fallthrough` passes unknown names on), then forwards to the public upstream resolvers and caches answers for 300 seconds.
  - `fritz.box` is forwarded to the router, which answers its own name and local devices.
- `hosts` maps each service name to the address of the host, one line per name: `<ip> <service>.hilberer.dev`. CoreDNS reloads the file within 10 seconds, so adding a service needs no restart.
- A name resolves to the host only; the port is chosen by the reverse proxy (`local-caddy`), which routes by host name.
- Names under the domain that are not in `hosts` go to the public resolvers, so any real public names keep working.
- The upstream is a public resolver instead of the router. If the router points its DNS setting at this host, forwarding back to the router would loop.

## Layout

| Path | Purpose |
|------|---------|
| `Corefile` | Server blocks as described above |
| `hosts` | Local names |
| `docker-compose.yml` | The `coredns` service on host port 53 (UDP and TCP) |
| `.env.example` | Optional settings; copy to `.env` (git-ignored) |
| `.github/workflows/deploy.yml` | Deploys on push to `main` via a self-hosted runner |

## Configuration

| Variable | Default | Meaning |
|----------|---------|---------|
| `UPSTREAM_DNS_1`, `UPSTREAM_DNS_2` | `1.1.1.1`, `9.9.9.9` | Public resolvers for non-local names |
| `ROUTER_DNS` | `192.168.178.1` | Router, used for `fritz.box` |
| `DNS_BIND` | `0.0.0.0` | Address the DNS port is published on |
| `COREDNS_VERSION` | `latest` | Pinned CoreDNS release |

## Run

```bash
docker compose up -d
nslookup <service>.hilberer.dev <host-ip>
```

To use it, set the host's address as the DNS server in the router's DHCP settings (or on individual clients). The host itself keeps its own resolver settings.

## Operations

- Add or rename a service: edit `hosts`; it is picked up automatically.
- Only IPv4 is served. The network has no IPv6 prefix, so there are no AAAA records.
- Update: `docker compose pull && docker compose up -d`.
