FROM python:3.12-slim

LABEL org.opencontainers.image.title="auth-api" \
      org.opencontainers.image.description="Auth API for InfraAdvisor AI — owns user identity and bearer token issuance/validation." \
      org.opencontainers.image.source="https://github.com/bitsbone/infra-advisor-ai"

# Pull Debian security updates published after the base image was built
# (glibc, openssl, shadow, libzstd); the slim tag lags the security archive.
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Install from the committed lockfile, like agent-api and mcp-server. The old
# `uv pip install --system .` ignored uv.lock, so each build re-resolved: when
# SQLAlchemy 2.1 made psycopg 3 the default postgresql:// driver, a fresh image
# crashed on import with "No module named 'psycopg'".
COPY pyproject.toml uv.lock ./
# uv is bind-mounted for this step only, so its binary (and the Rust crates
# compiled into it) never ships in the runtime image.
RUN --mount=from=ghcr.io/astral-sh/uv:latest,source=/uv,target=/bin/uv \
    uv sync --no-dev --frozen

COPY src/ ./src/

ENV PYTHONPATH=/app/src

RUN groupadd --gid 1000 appuser && useradd --uid 1000 --gid 1000 --no-create-home --shell /bin/false appuser
USER appuser

CMD ["/app/.venv/bin/uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8002"]
