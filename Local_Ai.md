Task Handoff: Decepticon + Hermes Agent Deployment on Dokploy

Goal

Deploy Decepticon (autonomous red team agent stack) and Hermes Agent (nousresearch/hermes-agent:latest web UI/gateway harness) together in a single Dokploy Docker Compose stack so Hermes is pre-configured out of the box to orchestrate Decepticon and Neo4j via MCP and route LLM calls through LiteLLM.

Server & Environment Context

Platform: Dokploy (Docker Compose stack deployment).

Dokploy Compose Path: /etc/dokploy/compose/dnsserver-decpitcon-bivsql/code/docker-compose.yml
(Path stays the same when updating the existing service's Git repo; changes only if deleted and recreated as a new Compose service.)

Port Conflict Resolution: Host port 9100 is occupied by node_exporter. SKILLOGY_REST_PORT=9101 is set in Dokploy's Environment tab to remap skillogy.

Internal Auth / Keys: OPENAI_API_KEY on Hermes is set to ${LITELLM_MASTER_KEY:-sk-decepticon-master} purely to authenticate against the internal LiteLLM gateway (http://litellm:4000/v1). Real provider API keys stay in LiteLLM/Decepticon.

What Is Already Done

1. Host Config Created & Validated

/opt/hermes-data/config.yaml exists on the host (mounted into the container at /opt/data/config.yaml) and uses inline JSON-style arrays ([...]) for args to avoid terminal paste indentation bugs:

model:
  provider: custom
  base_url: http://litellm:4000/v1
  default: auto

mcp_servers:
  neo4j:
    command: "npx"
    args: ["-y", "@alanse/mcp-neo4j-server"]
    env:
      NEO4J_URI: "bolt://neo4j:7687"
      NEO4J_USERNAME: "neo4j"
      NEO4J_PASSWORD: "decepticon-graph"
    enabled: true
    timeout: 60
    connect_timeout: 60

  decepticon:
    command: "docker"
    args: ["compose", "-f", "/etc/dokploy/compose/dnsserver-decpitcon-bivsql/code/docker-compose.yml", "--profile", "cli", "run", "--rm", "-T", "cli", "decepticon", "mcp", "serve"]
    enabled: true
    timeout: 120
    connect_timeout: 60
    tools:
      resources: true
      prompts: true


2. Hermes Service Added to Forked docker-compose.yml

Image: nousresearch/hermes-agent:latest (command: gateway run)

Ports: 127.0.0.1:${HERMES_DASHBOARD_PORT:-9119}:9119, 127.0.0.1:${HERMES_API_PORT:-8642}:8642

Volumes: /opt/hermes-data:/opt/data, /var/run/docker.sock:/var/run/docker.sock, /etc/dokploy/compose/dnsserver-decpitcon-bivsql/code:/etc/dokploy/compose/dnsserver-decpitcon-bivsql/code:ro

Env vars: HERMES_DASHBOARD=1, HERMES_DASHBOARD_HOST=0.0.0.0, HERMES_DASHBOARD_BASIC_AUTH_USERNAME, HERMES_DASHBOARD_BASIC_AUTH_PASSWORD, HERMES_DASHBOARD_BASIC_AUTH_SECRET, OPENAI_API_KEY=${LITELLM_MASTER_KEY:-sk-decepticon-master}

Dependencies: litellm (service_healthy), neo4j (service_healthy) on decepticon-net.

Current Blocker

Dokploy failed to deploy the forked docker-compose.yml with a YAML error:
All mapping items must start at the same column at line 36, column 1: logging: *default-logging

Root cause: Pasting/editing in the Compose file stripped leading spaces from YAML list items (- ), leaving them flush left at column 0.

Fix in progress: Convert list items (ports, volumes, networks) to inline arrays [...] (and use key-value map syntax for environment) in docker-compose.yml, and verify no other -  lines sit at column 0 anywhere in the file.

Next Steps to Execute

Finish fixing indentation / inline arrays in the forked docker-compose.yml, push/save, and redeploy in Dokploy.

Confirm /etc/dokploy/compose/dnsserver-decpitcon-bivsql/code/docker-compose.yml still matches the project folder name after deploy (ls /etc/dokploy/compose/).

Verify decepticon-hermes loads the MCP config:

docker exec -it decepticon-hermes hermes mcp list

docker exec -it decepticon-hermes hermes mcp test neo4j

docker exec -it decepticon-hermes hermes mcp test decepticon
(Watch for docker: not found or missing npx inside the nousresearch/hermes-agent:latest container.)

Verify OPENAI_API_KEY in decepticon-hermes matches LITELLM_MASTER_KEY in decepticon-litellm.

Map a domain/HTTPS proxy in Dokploy to the hermes service on port 9119 if external dashboard access is needed.
