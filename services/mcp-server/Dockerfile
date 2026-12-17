FROM python:3.12-slim

LABEL org.opencontainers.image.title="mcp-server" \
      org.opencontainers.image.description="Python MCP server exposing InfraAdvisor's infrastructure-data tools (NBI, EIA, FEMA, TWDB, ERCOT, knowledge base) over the Model Context Protocol." \
      org.opencontainers.image.source="https://github.com/bitsbone/infra-advisor-ai"

# Pull Debian security updates published after the base image was built
# (glibc, openssl, shadow, libzstd); the slim tag lags the security archive.
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Copy dependency files first for layer caching
COPY pyproject.toml uv.lock ./

# Install production dependencies (no dev extras)
# uv is bind-mounted for this step only, so its binary (and the Rust crates
# compiled into it) never ships in the runtime image.
RUN --mount=from=ghcr.io/astral-sh/uv:latest,source=/uv,target=/bin/uv \
    uv sync --no-dev --frozen

# Copy application source
COPY src/ ./src/

# DD_VERSION injected at build time by CI (defaults to "local")
ARG DD_VERSION=local
ENV DD_VERSION=${DD_VERSION}

# Git metadata for Datadog source code integration
ARG DD_GIT_REPOSITORY_URL
ARG DD_GIT_COMMIT_SHA
ENV DD_GIT_REPOSITORY_URL=${DD_GIT_REPOSITORY_URL}
ENV DD_GIT_COMMIT_SHA=${DD_GIT_COMMIT_SHA}

# Service identification (overridden per-pod in K8s via env)
ENV DD_SERVICE=infratools-mcp
# SAM.gov authenticates with a query parameter. Never attach query strings to
# auto-instrumented HTTP spans because they may contain that client credential.
ENV DD_TRACE_HTTP_CLIENT_TAG_QUERY_STRING=false
# Provider adapter telemetry is metadata-only. Keep automatic LLMObs payload
# extraction off even when the image runs outside the Kubernetes manifest.
ENV DD_LLMOBS_ENABLED=false
ENV PYTHONPATH=/app/src

RUN groupadd --gid 1000 appuser && useradd --uid 1000 --gid 1000 --no-create-home --shell /bin/false appuser
USER appuser

EXPOSE 8000

CMD ["/app/.venv/bin/uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
