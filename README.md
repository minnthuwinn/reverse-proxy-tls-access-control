# IP-008 — Reverse Proxy, TLS & Layered Access Control

**Status:** Professional infrastructure case — partial historical validation; final rollout not verified.

## Problem

An application integration required NGINX to front IIS and ASP.NET Core applications. The proxy needed to handle HTTPS correctly while routing requests to the intended application. The design also considered moving to a private upstream path and layered access restrictions.

## What I did and why

I worked on NGINX web-proxy integration for the application environment. The recovered technical handover records an HTTPS staging path that worked and investigation of two distinct HTTP symptoms: an unexpected 307 redirect and IIS 500.19, an invalid-configuration error.

These symptoms belong to different diagnostic layers. Redirect behavior needs to be understood in terms of request scheme, hostname and application policy; an IIS configuration error needs investigation at the application server rather than a generic proxy timeout change.

A private-upstream cutover was proposed. The final access-rule implementation and enforcement evidence have not been recovered, so layered access control is presented as a design objective rather than a proven security outcome.

## Verification and result

The historical handover records a successful HTTPS staging response (HTTP 200). The original commands, exact test scope and output are unavailable. This verifies the reported staging result only, not a final production rollout, certificate lifecycle, access denial or end-to-end security validation.

## Supporting documentation

- [Proxy architecture and access-control design](docs/architecture.md)
- [Troubleshooting observations and validation plan](docs/validation.md)

The original detailed handover was not fully recovered. This case is intentionally limited to supported observations and proposed decisions, pending confirmation of the final rollout.
