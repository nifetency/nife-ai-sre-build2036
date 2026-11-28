# Nife AI SRE for BUILD 2036

Entry for BUILD 2036 (TiE Global Summit 2026), challenge: Digital Infrastructure.

Team: Nife (solo entry). Team leader: Nida Sahar Rafee, Nife Apps Labs Private Limited.

## What it is

Nife AI SRE is the incident-response layer of [Nife](https://nife.io), a control plane for cloud, edge and AI infrastructure. It watches uptime, response time, logs and alerts, explains in plain language what likely caused an incident, and recommends actions that can be fixed or automated.

It is model-agnostic. It runs on open-weight LLMs such as Mistral, served locally via Ollama, and the model can be swapped.

## Who it is for

Small teams and public-sector IT that run many services across clouds and data centres, where slow root-cause analysis means long outages.

## How data is handled

The agent reaches workloads through an outbound-only connection. Workload data stays in the customer environment. Only control-plane metadata leaves.

## Demo

A 3:30 walkthrough of the Nife dashboard in Demo Mode with sample data. The AI SRE section starts at about 2:50.

https://drive.google.com/file/d/1JHGAdVxFca7TUQGgP-cu52A4RsZ2Jj2v/view

All incidents, services and numbers in the video are sample data.

## What is in this repository

- `docs/architecture.md`: components and data flow.
- `docs/integration.md`: how AI assistants and scripts reach Nife through public interfaces.

This repository holds the documentation for the entry. The Nife platform itself is a commercial product and is not in this repository.

## Related public Nife code

- Nife MCP server (MIT): https://github.com/nifetency/nife-mcp-server
- Nife docs: https://docs.nife.io

## Licence

MIT. See `LICENSE`.
