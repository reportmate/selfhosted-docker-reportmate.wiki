# selfhosted-docker-reportmate

Deployment tooling for running ReportMate on your own infrastructure. This repo
holds a Docker Compose stack, a consolidated PostgreSQL schema, and a Packer
template that bakes the same stack into a VM appliance image.

It builds no application code. The dashboard and the API are pulled as
published container images from GitHub Container Registry:

- `ghcr.io/reportmate/web`
- `ghcr.io/reportmate/reportmate-api`

## Where this sits

ReportMate agents on your endpoints post module data to the API. The API writes
it to PostgreSQL. The Next.js dashboard reads through the API. This repo wires
those three pieces together on a single host.

```
agents  ->  api (8000)  ->  postgres (5432)
                ^
                |
             web (3000)
```

If you would rather run ReportMate on managed cloud services, use the Terraform
modules instead of this repo.

## Contents

- [[Getting Started]] — from a clean host to a running dashboard.
- [[Services]] — every Compose service, its image, ports, volumes, and purpose.
- [[Configuration]] — every environment variable the stack consumes.
- [[Appliance Image]] — what the Packer build produces and how first boot works.
- [[Backup and Restore]] — what state exists and how to copy it out.
- [[Upgrading]] — moving between image tags.
- [[TLS and Reverse Proxy]] — putting the stack behind HTTPS.
- [[Troubleshooting]] — failure modes with the actual error text.

## Other ReportMate repos

| Repo wiki | What it is |
|---|---|
| [reportmate-api](https://github.com/reportmate/reportmate-api/wiki) | FastAPI ingest + query backend |
| [reportmate-app-web](https://github.com/reportmate/reportmate-app-web/wiki) | Next.js dashboard |
| [reportmate-client-win](https://github.com/reportmate/reportmate-client-win/wiki) | Windows agent (C# / .NET) |
| [reportmate-client-mac](https://github.com/reportmate/reportmate-client-mac/wiki) | macOS agent |
| [reportmate-cli](https://github.com/reportmate/reportmate-cli/wiki) | Cross-platform admin CLI |
| [reportmate-mcp](https://github.com/reportmate/reportmate-mcp/wiki) | MCP server exposing the fleet to AI agents |
| [terraform-azurerm-reportmate](https://github.com/reportmate/terraform-azurerm-reportmate/wiki) | Azure deployment module |
| [terraform-aws-reportmate](https://github.com/reportmate/terraform-aws-reportmate/wiki) | AWS deployment module |
| [reportmate-website](https://github.com/reportmate/reportmate-website/wiki) | Marketing site, reportmate.app |

## Licensing

The deployment tooling in this repo — Compose files, Packer templates, schema,
and scripts — is MIT licensed. The application images it pulls are licensed
separately: the server (API and dashboard) under AGPL-3.0, the clients under
MIT.
