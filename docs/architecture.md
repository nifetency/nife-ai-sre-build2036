# Architecture

```mermaid
flowchart LR
  subgraph Customer["Customer environment (VPC, data centre, edge)"]
    W[Workloads and clusters] --> A[Nife agent, outbound-only]
  end
  A -- control-plane metadata only --> CP
  subgraph CP["Nife control plane"]
    API[GraphQL API]
    M[Monitoring, alerts, logs]
    SRE[AI SRE service: root cause, recommended actions]
    LLM[(Open-weight LLM via Ollama, swappable)]
    API --- M --- SRE --- LLM
  end
  CP --> D[Operator dashboard]
  CP --> S[Slack alerts]
  CP --> MCP[Nife MCP server and CLI]
```

## Flow

1. An alert or uptime check fires.
2. AI SRE gathers metrics, logs and recent deploys.
3. It explains the likely root cause.
4. It recommends actions, for example restart pods, scale a connection pool or raise memory limits.
5. The action is fixed in remediation, or automated.
6. The team gets an alert.
