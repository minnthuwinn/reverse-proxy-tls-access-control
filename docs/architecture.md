# Proxy architecture and access-control design

## Anonymized logical reconstruction

```mermaid
flowchart LR
  C[HTTPS client] --> P[NGINX reverse proxy]
  P --> I[IIS / ASP.NET Core application]
  P -.->|Proposed private upstream path| U[Private application endpoint]
```

The solid path represents the application integration discussed in the source. The dashed path is proposed, not verified. The diagram is conceptual: actual network layout, ports, hostname, certificate identifiers, authentication endpoints and firewall rules are deliberately withheld.

## Engineering decisions

- Separate the client-facing HTTPS behavior from the upstream application response. Investigate scheme and host handling when the application returns an unexpected redirect.
- Distinguish an application-server configuration error from a proxy connectivity problem.
- Consider a private upstream path to reduce direct exposure. Its final deployment is unverified.
- Treat network restrictions, proxy-level access policy and application authentication as distinct possible controls. No specific set of deployed rules or enforcement results is claimed.

A representative configuration is intentionally omitted until the actual forwarding and access-control behavior can be established.
