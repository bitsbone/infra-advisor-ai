FROM python:3.12-slim

LABEL org.opencontainers.image.title="load-generator" \
      org.opencontainers.image.description="Kubernetes CronJob that samples a checked-in query corpus and publishes synthetic load to InfraAdvisor's agent API for testing and evaluation." \
      org.opencontainers.image.source="https://github.com/bitsbone/infra-advisor-ai"

# Pull Debian security updates published after the base image was built
# (glibc, openssl, shadow, libzstd); the slim tag lags the security archive.
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Install from the committed lockfile like the other Python services. uv is
# bind-mounted for this step only so it never ships in the runtime image.
COPY pyproject.toml uv.lock ./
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

CMD ["/app/.venv/bin/python", "src/main.py"]
