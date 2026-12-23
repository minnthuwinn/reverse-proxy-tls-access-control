# Troubleshooting and validation — IP-008

## Historical observations

| Observation | Evidence boundary |
| --- | --- |
| HTTPS staging response worked (HTTP 200) | Reported in the historical technical handover; original request and response output not available |
| Unexpected HTTP 307 redirect | Recorded symptom; redirect cause and final corrective action not established |
| IIS HTTP 500.19 | Recorded configuration error; exact setting and confirmed fix not available |
| Private-upstream cutover | Proposed; completion and post-cutover observation not confirmed |
| Layered access control | Design scope; actual rules and allowed/denied results not recovered |

A single HTTP 200 does not validate all application paths, certificate renewal, security controls or availability.

## Suggested follow-up checks (not historical results)

- Compare a representative direct upstream response with a proxied response, retaining only sanitized scheme, status and redirect behavior.
- Confirm the expected hostname, TLS identity, forwarded scheme and redirect target.
- Separate TLS negotiation, proxy routing and IIS application configuration failures.
- Where access controls are implemented, check authorized access and denied access separately, including the intended direct-upstream exposure boundary.
- Record the actual change, owner and final post-cutover observations.

To complete this case, recover the original sanitized detailed handover showing the proxy configuration decisions, staging checks, access-control layers and final rollout status. Do not include raw configurations or any client-specific identifiers.
