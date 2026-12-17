FROM python:3.12-slim

LABEL org.opencontainers.image.title="agent-api" \
      org.opencontainers.image.description="Python Agent API for InfraAdvisor AI — FastAPI + LangGraph/LangChain routing to domain specialists, backed by the Python MCP server." \
      org.opencontainers.image.source="https://github.com/bitsbone/infra-advisor-ai"

# Pull Debian security updates published after the base image was built
# (glibc, openssl, shadow, libzstd); the slim tag lags the security archive.
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Copy dependency files first for layer caching
COPY pyproject.toml uv.lock ./

# Install production dependencies from the committed lockfile — --frozen
# makes the build fail rather than silently re-resolve if uv.lock and
# pyproject.toml ever drift out of sync. Without this (the previous
# `uv pip install --system -e .` invoked no lockfile at all), every image
# build re-resolved transitive dependencies fresh against whatever was
# newest on PyPI that day — which is how a `mcp` release that removed
# `mcp.shared.session` (a module ddtrace's mcp integration patch imports)
# broke this service without any dependency version change in this repo.
# Matches the pattern already used by services/mcp-server/Dockerfile.
# uv is bind-mounted for this step only, so its binary (and the Rust crates
# compiled into it) never ships in the runtime image.
RUN --mount=from=ghcr.io/astral-sh/uv:latest,source=/uv,target=/bin/uv \
    uv sync --no-dev --frozen

COPY src/ ./src/

ENV PYTHONPATH=/app/src
ENV PYTHONUNBUFFERED=1

# Git metadata for Datadog source code integration
ARG DD_GIT_REPOSITORY_URL
ARG DD_GIT_COMMIT_SHA
ENV DD_GIT_REPOSITORY_URL=${DD_GIT_REPOSITORY_URL}
ENV DD_GIT_COMMIT_SHA=${DD_GIT_COMMIT_SHA}

RUN groupadd --gid 1000 appuser && useradd --uid 1000 --gid 1000 --no-create-home --shell /bin/false appuser
USER appuser

EXPOSE 8001

CMD ["/app/.venv/bin/uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8001"]
