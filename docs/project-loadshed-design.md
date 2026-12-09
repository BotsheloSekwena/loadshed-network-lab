# Project Loadshed: Bridge Project Design

## Overview

Project Loadshed is a multi-site distributed system that keeps serving traffic while whole network sites are deliberately "load-shed" offline. It proves you can design the parts most portfolios skip: routing between networks, a hardened edge, service-to-service trust, and graceful failure.

The one-line pitch: *a polyglot microservice platform spread across three simulated data centres, linked by real dynamic routing, secured with mutual TLS, and stress-tested by a chaos controller that cuts sites on a load-shedding schedule.*

What it demonstrates:

- **Networking:** subnets, routers, BGP/OSPF route convergence, DNS, L4 vs L7 load balancing, packet captures as evidence.
- **System design:** gateway pattern, sync vs async communication, failover, idempotency, eventual consistency.
- **Security boundaries:** DMZ, segmented networks, firewall rules, mTLS with a private certificate authority, zero trust between services.
- **Polyglot stack:** C# (.NET), Node.js, Java and Docker, used for infrastructure rather than CRUD.

On top sits a **web application**: a customer order page, plus a live Control room where you trigger load-shedding stages and watch sites go dark and recover.

The lab runs entirely in Docker Compose (developed on an Apple M2 Mac); Kubernetes is a stretch goal.

## Concept

**Title:** Project Loadshed: a fault-tolerant, multi-site service mesh lab.

**The story:** a fictional logistics company, "Mzansi Freight", runs three regional sites: Johannesburg (primary), Cape Town (failover) and Durban (edge/warehouse). Each site is its own network. A chaos controller follows a load-shedding "stage" schedule and cuts power to sites, links, or adds latency. The system must keep accepting orders, reroute traffic, and reconcile data once a site returns. Users see all of this through the Mzansi Freight web app: customers place and track orders, and operators watch the three sites live from a Control room.

Why this framing works:

- Load-shedding maps neatly onto real infrastructure problems: partial outages, network partitions, degraded links, and recovery.
- "Stage 2" vs "Stage 6" gives a natural severity scale to demo and measure (latency, error rate, failover time).

## Core architecture

Traffic enters through one hardened edge, is authenticated once at the gateway, then is routed across a core router to whichever site is still alive. Every hop crosses a deliberate network boundary that can be pointed to, captured and explained.

```mermaid
flowchart TB
    client["Client (browser/app)"]

    subgraph DMZ["DMZ · 172.16.0.0/24"]
        edge["Edge proxy · TLS<br/>/ → web app, /api → gateway"]
        webapp["Web app (React)<br/>Order page · Control room"]
        gw["API gateway · JWT<br/>admin role unlocks stages"]
    end

    core["Core router · BGP peering"]

    subgraph JHB["Johannesburg · primary · 10.10.0.0/24"]
        rj["Router JHB · OSPF"]
        oj["Order service (Java)"]
        lj["Ledger service (C#)"]
        pj[("Postgres primary")]
    end

    subgraph CPT["Cape Town · failover · 10.20.0.0/24"]
        rc["Router CPT · OSPF"]
        oc["Order service (Java)"]
        lc["Ledger service (C#)"]
        pc[("Postgres replica")]
    end

    subgraph DBN["Durban · edge site · 10.30.0.0/24"]
        rd["Router DBN · OSPF"]
        nd["Notifications (Node.js)"]
        nats["NATS JetStream"]
    end

    subgraph MGMT["Management · 10.99.0.0/24"]
        chaos["Stage controller (chaos)"]
        obs["Prometheus · Grafana · Jaeger"]
    end

    client -->|"HTTPS :443"| edge
    edge --> webapp
    edge --> gw
    gw -->|"HTTP + request ID"| core
    core --> rj
    core --> rc
    core --> rd
    rj --- oj --- lj --- pj
    rc --- oc --- lc --- pc
    rd --- nd --- nats
    pj -. "streaming replication" .-> pc
    chaos -. "cuts links, adds latency" .-> JHB
    chaos -.-> CPT
    chaos -.-> DBN
    obs -. "scrapes metrics" .-> DBN
```

### North-south traffic (a customer places an order)

1. The browser loads the web app from the edge proxy, then resolves `api.loadshed.local` via CoreDNS and connects over HTTPS to the edge proxy in the DMZ.
2. The edge proxy terminates TLS, applies rate limits, and forwards to the API gateway.
3. The gateway validates the JWT, stamps an `X-Request-ID`, and picks the healthy order service (primary site first).
4. The packet leaves the DMZ through the core router, which knows each site's subnet via BGP, and enters the site router (OSPF inside the site).
5. The order service calls the ledger service over gRPC with mTLS, then publishes `order.created` to NATS.
6. The notification service in Durban consumes the event asynchronously; if Durban is shed, the message waits in JetStream.

### East-west traffic (services talking to services)

- **Synchronous:** gRPC over mTLS for calls that need an answer now (order → ledger). Each service presents a certificate from the private CA.
- **Asynchronous:** NATS events for anything that can happen later (notifications, audit). This is what lets the system survive a partition.
- **Data:** Postgres primary in Johannesburg streams to a replica in Cape Town; at Stage 6 the replica is promoted.

### Failure path (Stage 6: Johannesburg offline)

1. The Stage controller downs the Johannesburg router's uplink.
2. BGP withdraws the `10.10.0.0/24` route; the core router converges.
3. Gateway health checks fail for Johannesburg; the circuit breaker opens and traffic shifts to Cape Town.
4. The Cape Town replica is promoted; idempotency keys stop duplicated orders from retried requests.
5. When power returns, Johannesburg rejoins as a replica and the reconciliation is documented.

### Protocol layers in play

| Layer | Where it appears | What it proves |
| --- | --- | --- |
| L2/L3 (network) | Docker bridge networks, subnets, FRR routers, IP forwarding | Addressing, routing tables, `traceroute` across sites |
| L3 routing protocols | OSPF inside sites, BGP between sites | Dynamic route convergence and withdrawal |
| L4 (transport) | HAProxy TCP mode, `tc netem` latency/loss, firewall port rules | TCP behaviour under loss, L4 vs L7 balancing |
| L5–6 (session/security) | TLS at the edge, mTLS between services | Certificate chains, handshakes, zero trust |
| L7 (application) | HTTP/REST at the gateway, WebSockets to the Control room, gRPC internally, NATS messaging, DNS | API design, contracts across 3 languages, async patterns |

### Security boundaries

| Zone | Subnet | May talk to | Blocked from |
| --- | --- | --- | --- |
| Internet | — | Edge proxy on 443 only | Everything else |
| DMZ | 172.16.0.0/24 | Web app files; gateway → site services | Databases, management network |
| Site networks | 10.10/10.20/10.30.0.0/24 | Each other via the core router, over mTLS | DMZ (no inbound from sites) |
| Data tier | inside each site | Only its own site's services | Gateway, internet |
| Management | 10.99.0.0/24 | Scrapes metrics, runs chaos | The DMZ, except the gateway's admin-only stage route |

## Tech stack

Every component is open source, runs in Docker, and was picked to show one specific skill. The whole lab fits in roughly 4–5 GB of RAM if containers are sized carefully (estimates are approximate; measure with `docker stats`). All images below have ARM64 builds for Apple Silicon.

| Layer | Component | Why it is here | Approx. RAM |
| --- | --- | --- | --- |
| Orchestration | Docker Compose (multiple networks, `internal: true`) | Defines the topology as code | — |
| Routing | FRRouting (FRR) containers, one router per site + a core router | Real OSPF inside sites, BGP between sites; route withdrawal on failure | 50 MB each |
| Firewall | `iptables`/`nftables` rules on each router | Enforces which subnets may talk; default deny | — |
| Edge / L7 proxy | NGINX or HAProxy | TLS termination, rate limiting, health-checked upstreams; serves the web app | 30 MB |
| Web front end | React + Vite (or Blazor WebAssembly) | Customer order page and live Control room; live updates over WebSockets or Server-Sent Events | Static files, ~0 MB extra |
| API gateway | Node.js (Fastify or Express), custom-built | JWT validation, roles (customer vs admin), routing, request IDs, circuit breaking | 100 MB |
| DNS | CoreDNS | Site-aware service names, failover records | 30 MB |
| Order service | Java (Spring Boot) | Accepts orders, publishes events | 350 MB (cap the JVM heap) |
| Ledger service | C# (.NET 8 minimal API) + PostgreSQL | Idempotent writes, gRPC server | 150 MB + 150 MB |
| Notification service | Node.js | Consumes events, simulates SMS/email | 80 MB |
| Messaging | NATS JetStream (lighter) or RabbitMQ | Async events that survive a site outage | 50–150 MB |
| Internal RPC | gRPC over mTLS | Typed contracts across three languages | — |
| PKI | `step-ca` or an OpenSSL script | Private certificate authority and service certificates | 30 MB |
| Observability | Prometheus, Grafana, Jaeger all-in-one (OpenTelemetry) | Metrics, dashboards and traces of failovers | 600 MB |
| Chaos | Python or Node.js "Stage controller" using `tc netem` and `ip link` | Cuts links, adds latency and packet loss on a schedule; admin API for the Control room | 50 MB |
| CI | GitHub Actions | Builds images, runs integration and failover tests | — |

Postgres runs as one primary in Johannesburg with a streaming replica in Cape Town: a real failover story without the memory cost of a database per service.

## Implementation roadmap

Ten phases (0 to 9), each ending in something demoable and committed with a tag (`v0.1` to `v0.9`). Roughly 1–2 weeks per phase part-time. A phase starts only once the previous one's "done when" passes.

1. **Phase 0 — Topology on paper (2–3 days)**
   - Draw the subnets, IP plan (`10.10.0.0/24` JHB, `10.20.0.0/24` CPT, `10.30.0.0/24` DBN, `172.16.0.0/24` DMZ) and the trust zones.
   - Sketch the two web pages (order page, Control room).
   - Write the first Architecture Decision Record (ADR-001: Compose over Kubernetes).
   - *Done when:* the diagram and IP table are in `docs/` and every arrow can be explained.
2. **Phase 1 — The network fabric**
   - Create the Docker networks and one FRR router per site plus a core router; enable IP forwarding (`cap_add: NET_ADMIN`).
   - Start with static routes, then switch to OSPF inside sites and BGP between them.
   - *Done when:* a container in Durban can `traceroute` to Johannesburg through the routers, and `vtysh -c "show ip bgp"` shows the learned routes.
3. **Phase 2 — Security boundaries**
   - Add default-deny firewall rules: only the DMZ reaches the gateway; only the gateway reaches services; only services reach databases.
   - *Done when:* a scripted test proves allowed paths succeed and forbidden ones time out.
4. **Phase 3 — Services and contracts**
   - Build the Java order service, C# ledger service and Node.js notification service with health endpoints.
   - Define `.proto` files for gRPC; add NATS for the `order.created` event.
   - *Done when:* an order placed via `curl` produces a ledger entry and a notification, and the flow is captured in a Wireshark `.pcap`.
5. **Phase 4 — The edge, the gateway and the order page**
   - NGINX/HAProxy terminates TLS, rate-limits, serves the web app on `/` and forwards `/api` to the gateway.
   - The Node.js gateway validates JWTs, adds a request ID, and routes by path.
   - Build the first web page: log in, place an order, see its status.
   - *Done when:* an order can be placed from the browser, and requests without a valid token get 401 at the gateway and never reach a service.
6. **Phase 5 — Zero trust with mTLS**
   - Stand up the private CA; issue a certificate per service; require client certificates on every gRPC call.
   - *Done when:* a rogue container on the same network is rejected during the TLS handshake.
7. **Phase 6 — Observability**
   - Instrument all three languages with OpenTelemetry; ship metrics to Prometheus and traces to Jaeger; build one Grafana dashboard.
   - *Done when:* one trace shows a request crossing gateway → order → ledger across two sites.
8. **Phase 7 — The Stage controller (chaos)**
   - Script stages: Stage 2 adds 200 ms latency, Stage 4 drops a link, Stage 6 takes Johannesburg fully offline.
   - Add retries with backoff, circuit breakers, idempotency keys, and Postgres replica promotion.
   - *Done when:* at Stage 6 the system keeps taking orders via Cape Town, and failover time and error rate can be reported from Grafana.
9. **Phase 8 — The Control room**
   - Build the admin page: a panel of the three sites with live status lights, the current stage, and order throughput.
   - Push live updates from the gateway over WebSockets (or Server-Sent Events), and add Stage 2/4/6 buttons that call the Stage controller through an admin-only gateway route.
   - *Done when:* clicking "Stage 6" turns Johannesburg red, Cape Town takes over, and an order placed on the customer page during the outage still succeeds; a customer account gets 403 on the stage buttons.
10. **Phase 9 — Polish and publish**
    - CI pipeline that boots the lab and runs a failover test; README, ADRs, recorded demo of the Control room.
    - *Done when:* a stranger can clone the repo, run `make up`, open the web app in a browser, and press Stage 6 successfully.

## README plan

The top screen of the README must show the architecture diagram, the failure demo, and the one-line pitch. Readers who go further want decisions and evidence.

1. **Title, one-line pitch, badges** (CI passing, licence, languages).
2. **Demo GIF** (15 seconds): the Control room as Stage 6 hits, Johannesburg turns red, error rate spikes, then recovers via Cape Town.
3. **Architecture diagram** in Mermaid plus a polished PNG from draw.io or Excalidraw.
4. **What this demonstrates:** 5–6 bullets mapping features to skills (BGP failover, mTLS, DMZ segmentation, gRPC across 3 languages).
5. **Traffic flow walkthrough:** a Mermaid sequence diagram of one order from browser to ledger.
6. **Network design:** the IP plan table, trust zones, and the firewall rules matrix (source → destination → port → allowed).
7. **Failure scenarios and results:** a table of each stage, what breaks, what the system does, and measured failover time.
8. **Design decisions:** links to ADRs in `docs/adr/`, each with context, decision, trade-offs and rejected alternatives.
9. **Quick start:** three commands, prerequisites, and RAM needed.
10. **Limitations and next steps.**

Evidence to include:

- `.pcap` files and Wireshark screenshots showing the TLS handshake and a BGP UPDATE/WITHDRAW message.
- `show ip route` output before and after a failure.

## Stretch goals

- Move to k3d/kind with Cilium for network policies and eBPF visibility.
- Add a WireGuard tunnel between two sites to simulate an encrypted WAN link.
- Terraform a single site onto a free-tier cloud VM so one "region" is genuinely remote.
- Add an Envoy sidecar to one service and compare it with the hand-rolled mTLS.
- Write a load test (k6) and publish latency percentiles per load-shedding stage.
