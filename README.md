# Dynatrace plugin for Gemini Agent

Three read-only skills that turn live Dynatrace data into an incident brief, a release recommendation or a list of
capacity savings. They use the Dynatrace remote MCP connector in Gemini, so there is nothing to install locally.

| Skill | Ask it |
|---|---|
| `dynatrace-davis-root-cause` | "Why is checkout failing?", "What is the root cause of P-12345?" |
| `dynatrace-slo-release-health` | "Did this morning's release burn our error budget?", "Ship or roll back?" |
| `dynatrace-cloud-finops-drift` | "Which GKE workloads are over-provisioned?", "Where did CPU usage jump this week?" |

## Prerequisites

- A Dynatrace environment on the latest Dynatrace platform, with data in Grail.
- The Dynatrace connector enabled in Gemini. Each user signs in with their own Dynatrace account and sees only the
  data their permissions allow.

## Permissions

Users need access to the MCP server (`mcp-gateway:servers:read`, `mcp-gateway:servers:invoke`) and read access in
Grail to the data the skills query: buckets, problems and events, logs, metrics, spans, business events, and
Smartscape. The [MCP server documentation](https://docs.dynatrace.com/docs/shortlink/dynatrace-mcp-server) has the
full list. If a permission is missing, the skill says which evidence it could not read.

## What the data needs to contain

| To get | Dynatrace needs |
|---|---|
| Root cause evidence | Logs or traces for the affected services |
| Release comparison | Deployment events, or a release time from the user |
| Guardian results | Site Reliability Guardian validations |
| Kubernetes efficiency | Kubernetes monitoring, and resource requests on the workloads |
| Google Cloud efficiency | The Dynatrace Google Cloud integration |

## Limits

- **Read-only.** The skills do not restart, scale, roll back, or change alerts.
- **Saved SLOs are not readable** through the connector. The release skill calculates the success rate, error budget
  and burn rate from request data and a target you give it. Official SLO status is in the Service-Level Objectives app.
- **No currency amounts.** The FinOps skill reports CPU, memory and instances unless you supply prices.

## Support

[Dynatrace documentation](https://docs.dynatrace.com) and [support](https://www.dynatrace.com/support/).
Privacy: [Dynatrace privacy policy](https://www.dynatrace.com/company/trust-center/privacy/).

## License

Apache-2.0. See `LICENSE.txt`.
