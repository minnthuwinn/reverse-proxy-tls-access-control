# Validation and evidence boundaries — IP-008

## Historical evidence

| Observation | What it supports | What it does not establish |
| --- | --- | --- |
| Working HTTPS staging response (HTTP 200), recorded in the historical technical handover | The reported staging request received a successful HTTP response through the HTTPS integration | Complete application coverage, certificate identity checks, production cutover or availability |
| Unexpected HTTP 307 | A redirect symptom was encountered | Its precise cause, redirect target or verified fix |
| IIS HTTP 500.19 | An IIS configuration-error symptom was encountered | The invalid setting or verified remediation |
| Proposed private-upstream path and layered access control | Broader design scope | Deployment, enforcement or post-cutover verification |

The available evidence is a retrospective technical handover; original commands, response transcripts, deployed revision and exact change sequence were not recovered. No additional live tests were performed for this documentation.

## Follow-up checks — suggested, not performed here

- Compare representative upstream and proxy responses; record the request scheme, hostname and redirect behavior.
- Verify the expected TLS identity and forwarded scheme independently of application response status.
- If the private path is deployed, confirm representative application requests and the intended reachability boundary.
- If access restrictions are implemented, document authorized and denied cases separately.

Evidence needed to expand the case beyond staging: a sanitized description of the actual proxy and access-control changes, observed allowed/denied behavior, and final cutover status with representative post-change results. These are not required to describe the limited historical staging outcome.

## Scope separation

Other recovered records concern a separate NGINX domain change and a separate certificate-automation deployment. They do not establish results for this IIS / ASP.NET Core integration and were not used as evidence for IP-008.
