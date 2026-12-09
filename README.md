# Project Loadshed

**A multi-site microservice platform that survives simulated load-shedding.** Three simulated data centres (Johannesburg, Cape Town, Durban) are linked by real BGP/OSPF routing, secured with mTLS and a segmented DMZ, and stress-tested by a chaos controller that cuts sites on a load-shedding schedule. A web app lets customers place orders and lets operators watch failover live from a Control room.

> 🚧 **Status:** Phase 0 complete (design and network plan). Building in public; see the roadmap below.

## Architecture

```mermaid
flowchart TB
    client["Client (browser)"] -->|"HTTPS :443"| edge
    subgraph DMZ["DMZ · 172.16.0.0/24"]
        edge["Edge proxy"] --> webapp["Web app"]
        edge --> gw["API gateway"]
    end
    gw --> core["Core router · BGP"]
    core --> JHB["Johannesburg · primary<br/>10.10.0.0/24"]
    core --> CPT["Cape Town · failover<br/>10.20.0.0/24"]
    core --> DBN["Durban · edge site<br/>10.30.0.0/24"]
    chaos["Stage controller"] -. "load-sheds" .-> JHB
    chaos -.-> CPT
    chaos -.-> DBN
```

Full design: [docs/project-loadshed-design.md](docs/project-loadshed-design.md) · IP plan: [docs/network/ip-plan.md](docs/network/ip-plan.md)

## Tech stack

Docker Compose · FRRouting (BGP/OSPF) · nftables · NGINX/HAProxy · Node.js · Java (Spring Boot) · C# (.NET 8) · PostgreSQL · NATS JetStream · gRPC + mTLS · React · Prometheus · Grafana · Jaeger · GitHub Actions

## Roadmap

- [x] **Phase 0:** Topology, IP plan, trust zones, ADR-0001
- [ ] **Phase 1:** Network fabric (FRR routers, OSPF + BGP)
- [ ] **Phase 2:** Security boundaries (default-deny firewall)
- [ ] **Phase 3:** Services and gRPC contracts
- [ ] **Phase 4:** Edge proxy, API gateway and order page
- [ ] **Phase 5:** Zero trust with mTLS
- [ ] **Phase 6:** Observability
- [ ] **Phase 7:** Stage controller (chaos)
- [ ] **Phase 8:** Control room
- [ ] **Phase 9:** Polish and publish (v1.0)

## Design decisions

| ADR | Decision |
| --- | --- |
| [0001](docs/adr/0001-docker-compose-over-kubernetes.md) | Docker Compose over Kubernetes |

## Repository layout

```
docs/
  adr/          Architecture Decision Records
  network/      IP plan, trust zones, routing design
  ui/           Web page sketches
```

Further folders (`network/`, `services/`, `web/`, `chaos/`, `observability/`) arrive phase by phase.

## Licence

MIT
