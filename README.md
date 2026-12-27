# IP-008 — NGINX Reverse Proxy & HTTPS Staging Validation

**Original portfolio scope:** Reverse Proxy, TLS & Layered Access Control  
**Case type:** Professional infrastructure work — staging integration, not a completed production security rollout.

## Problem

An IIS / ASP.NET Core application environment needed an NGINX reverse proxy that could present an HTTPS endpoint and forward requests to the application. The broader design also considered a private upstream path and layered access restrictions.

## What I did and why

I worked on the NGINX reverse-proxy integration and HTTPS staging path. The historical technical notes record two distinct application-facing symptoms: an unexpected HTTP 307 redirect and IIS HTTP 500.19.

The engineering distinction is important: a redirect calls for checking the request scheme, hostname and application redirect behavior; an IIS configuration error calls for checking the application-server configuration. Neither symptom alone establishes a network timeout or proves a TLS fault.

The intended private-upstream design and access-control layers were considered separately from the initial HTTPS staging integration. Their implementation and enforcement are outside the verified scope of this case.

## How I verified it

The original handover records a working HTTPS staging path with HTTP 200. That is a reported application-response observation, not a reproduced test: the original request, response transcript, certificate details and test coverage are unavailable.

## Result

The available evidence supports successful HTTPS staging integration for the reported request. It does not establish a completed production cutover, a confirmed root cause or fix for either earlier HTTP symptom, or successful access-control enforcement.

This case demonstrates application-facing infrastructure integration and the importance of validating proxy, TLS and application behavior independently.

## Technical documentation

- [Anonymized architecture and engineering considerations](docs/architecture.md)
- [Historical observations, evidence limits and follow-up checks](docs/validation.md)

Separate domain-migration and certificate-automation work is not included in this case.
