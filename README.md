# local-coredns

Homelab setup of [CoreDNS](https://coredns.io/): answers the local names under `hilberer.dev` from a hosts file and forwards everything else to the router. This repository only holds the configuration; the program is the upstream image `coredns/coredns`.

## Files

| File | Purpose |
|------|---------|
| `docker-compose.yml` | The `coredns` service on host port 53 (UDP and TCP) |
| `Corefile` | Names from `hosts` first, `fritz.box` to the router, everything else to public resolvers (`UPSTREAM_DNS_1`, `UPSTREAM_DNS_2`, default 1.1.1.1 and 9.9.9.9), cache 300 s |
| `hosts` | Local names, one `<ip> <service>.hilberer.dev` per line; edits are reloaded within 10 s |
| `.env.example` | Optional settings; copy to `.env` (git-ignored) |

## Run

```bash
docker compose up -d
nslookup cronn.hilberer.dev 192.168.178.45
```

The Pi itself and the router keep their current DNS settings; point a client or the router's DNS server setting at the Pi's address to use CoreDNS.

## Notes

- A name only resolves to the host; the port stays: `certprepper` 5173, `certprepper-api` 8010, `certprepper-mcp` 8001, `cronn` 8090, `expenses` 8020, `auth` 9100, `portainer` 9443 (HTTPS), `postgres` 5432.
- Names under `hilberer.dev` that are not in `hosts` are answered by the public resolvers, so public names keep working. Public upstreams (not the router) avoid a loop when the router's DNS server is set to this host.
- Update: `docker compose pull && docker compose up -d`; pin a release with `COREDNS_VERSION`.
