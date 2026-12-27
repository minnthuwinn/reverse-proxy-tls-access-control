# Architecture — IP-008

## HTTPS staging integration

```mermaid
flowchart LR
    C["Staging HTTPS client"] -->|HTTPS request| P["NGINX reverse proxy"]
    P -->|Proxied request| A["IIS / ASP.NET Core application"]
    A -->|Application response| P
    P -->|Reported HTTP 200| C
```

This is a logical reconstruction of the staging integration described in the historical handover, not a captured production topology or packet trace. The upstream transport, TLS termination details, certificate configuration and exact forwarding headers are not established by the recovered evidence.

## Engineering considerations

| Layer | What to distinguish |
| --- | --- |
| Client-facing HTTPS | TLS negotiation and endpoint identity versus the application's HTTP response |
| Reverse proxy | Host selection, forwarded scheme, upstream connectivity and response handling |
| Application | Redirect policy and IIS configuration errors |

An unexpected redirect should be investigated at the appropriate layer rather than treated as a generic proxy failure. An IIS 500.19 response indicates a configuration problem, but the failing setting and the actual corrective action are not documented.

## Broader design intent — not verified

The proposed private-upstream path and layered access control belong to the original design scope. Network-level restrictions, proxy-level policy and application authentication are distinct controls; no specific implementation or allowed/denied outcome is claimed here.

A production configuration, actual network addressing and security-rule details are intentionally excluded. The diagram does not imply that the proposed private route or any particular access-control rule was deployed.
