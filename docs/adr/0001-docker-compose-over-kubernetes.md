# ADR-0001: Docker Compose over Kubernetes

- **Status:** Accepted
- **Date:** 2026-12-09

## Context

Project Loadshed needs around 15–20 containers across eight isolated networks, with real routers between them. It is developed on a single laptop (Apple M2) and must be easy for anyone to clone and run.

The point of the project is to show how networks, routing and security boundaries work. Kubernetes hides most of that behind its own networking (CNI plugins, kube-proxy, Services), which would make the routing layer harder to see and explain.

## Decision

Use Docker Compose to define the whole lab: every network, subnet, static IP and router is declared explicitly in `docker-compose.yml`.

## Alternatives considered

| Option | Why not chosen |
| --- | --- |
| Kubernetes (k3d/kind) | Higher memory use; pod networking abstracts away the subnets and routers this project exists to show |
| Containerlab | Excellent for network labs, but less familiar to employers outside networking and needs Linux; Compose is the more transferable skill |
| Virtual machines (Vagrant/UTM) | Several GB of RAM per site; too heavy for one laptop |

## Consequences

- Every subnet, IP address and route is visible in one file, which makes the design easy to review.
- No automatic self-healing or scheduling: failover logic has to be built explicitly (health checks, BGP withdrawal, replica promotion). This is intentional, because building it is the point.
- Migration to k3d with Cilium is listed as a stretch goal, which would allow a before/after comparison.
