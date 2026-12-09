# IP plan and network topology

Every network segment in Project Loadshed is a separate Docker bridge network. Routers are FRRouting containers with one interface in each segment they join.

> **Docker reserves `.1` in every network** for the bridge on the host. No router or service uses `.1`. Containers inside a site have their default route set to the site router (`.254`), not Docker's `.1`, so traffic really passes through our routers.

## Segments

| Segment | Docker network | Subnet | Purpose |
| --- | --- | --- | --- |
| DMZ | `dmz` | 172.16.0.0/24 | Edge proxy, web app, API gateway, DNS |
| Transit: core ↔ JHB | `transit-jhb` | 10.0.1.0/29 | Point-to-point link between core and Johannesburg |
| Transit: core ↔ CPT | `transit-cpt` | 10.0.2.0/29 | Point-to-point link between core and Cape Town |
| Transit: core ↔ DBN | `transit-dbn` | 10.0.3.0/29 | Point-to-point link between core and Durban |
| Johannesburg LAN | `site-jhb` | 10.10.0.0/24 | Primary site services and database |
| Cape Town LAN | `site-cpt` | 10.20.0.0/24 | Failover site services and database replica |
| Durban LAN | `site-dbn` | 10.30.0.0/24 | Notifications and messaging |
| Management | `mgmt` | 10.99.0.0/24 | Out-of-band: monitoring, chaos control, router access |

The site LANs and transit links are created with `internal: true`, so they have no route to the internet. Only the edge proxy publishes a port to the host (443).

## Address assignments

### DMZ (172.16.0.0/24)

| Host | Address |
| --- | --- |
| Core router (DMZ interface) | 172.16.0.254 |
| Edge proxy (NGINX/HAProxy) | 172.16.0.10 |
| Web app (static files) | 172.16.0.11 |
| API gateway | 172.16.0.20 |
| CoreDNS | 172.16.0.53 |

### Transit links (/29 each)

| Link | Core side | Site side |
| --- | --- | --- |
| core ↔ JHB | 10.0.1.2 | 10.0.1.3 |
| core ↔ CPT | 10.0.2.2 | 10.0.2.3 |
| core ↔ DBN | 10.0.3.2 | 10.0.3.3 |

### Site LANs

| Host | Johannesburg | Cape Town | Durban |
| --- | --- | --- | --- |
| Site router | 10.10.0.254 | 10.20.0.254 | 10.30.0.254 |
| Order service (Java) | 10.10.0.10 | 10.20.0.10 | — |
| Ledger service (C#) | 10.10.0.11 | 10.20.0.11 | — |
| Notification service (Node.js) | — | — | 10.30.0.10 |
| PostgreSQL | 10.10.0.20 (primary) | 10.20.0.20 (replica) | — |
| NATS JetStream | — | — | 10.30.0.20 |

### Management (10.99.0.0/24)

| Host | Address |
| --- | --- |
| Core router | 10.99.0.2 |
| Router JHB | 10.99.0.3 |
| Router CPT | 10.99.0.4 |
| Router DBN | 10.99.0.5 |
| Prometheus | 10.99.0.10 |
| Grafana | 10.99.0.11 |
| Jaeger | 10.99.0.12 |
| Stage controller | 10.99.0.20 |

## Routing

| Router | BGP AS | Advertises | OSPF |
| --- | --- | --- | --- |
| Core | 65000 | 172.16.0.0/24 (DMZ) | — |
| Router JHB | 65010 | 10.10.0.0/24 | Area 0 on the JHB LAN |
| Router CPT | 65020 | 10.20.0.0/24 | Area 0 on the CPT LAN |
| Router DBN | 65030 | 10.30.0.0/24 | Area 0 on the DBN LAN |

AS numbers come from the private range (64512–65534). eBGP runs over each transit link, so the core learns every site subnet. When a site is shed, its BGP session drops and its route is withdrawn.

## Trust zones

| From ↓ / To → | DMZ | Site services | Databases | Management |
| --- | --- | --- | --- | --- |
| Internet (host) | 443 to edge proxy only | ✗ | ✗ | ✗ |
| DMZ | ✓ | Gateway only (gRPC/HTTP) | ✗ | Gateway → Stage controller admin API only |
| Site services | ✗ (replies only) | ✓ over mTLS | Own site only | ✗ |
| Management | ✗ | Metrics scrape only | Metrics scrape only | ✓ |

These rules become `nftables` rules on the routers in Phase 2.
