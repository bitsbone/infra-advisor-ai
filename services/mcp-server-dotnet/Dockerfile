ARG DD_GIT_REPOSITORY_URL
ARG DD_GIT_COMMIT_SHA

# ── Stage 1: build ─────────────────────────────────────────────────────────────
FROM mcr.microsoft.com/dotnet/sdk:10.0-resolute AS build
WORKDIR /src
COPY InfraAdvisor.McpServer.csproj ./
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app/publish --no-restore

# ── Stage 2: runtime ───────────────────────────────────────────────────────────
FROM mcr.microsoft.com/dotnet/aspnet:10.0-resolute AS runtime
# Pull Ubuntu security updates published after the base image was built;
# the floating tag lags the security archive between .NET servicing releases.
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

LABEL org.opencontainers.image.title="mcp-server-dotnet" \
      org.opencontainers.image.description=".NET MCP server implementing the same 11 infrastructure-data tools as the Python MCP server, with .NET provider adapters and OpenTelemetry." \
      org.opencontainers.image.source="https://github.com/bitsbone/infra-advisor-ai"

ARG DD_GIT_REPOSITORY_URL
ARG DD_GIT_COMMIT_SHA
ENV DD_GIT_REPOSITORY_URL=${DD_GIT_REPOSITORY_URL}
ENV DD_GIT_COMMIT_SHA=${DD_GIT_COMMIT_SHA}
ENV ASPNETCORE_URLS=http://+:8000

EXPOSE 8000

COPY --from=build /app/publish .

USER app

ENTRYPOINT ["dotnet", "InfraAdvisor.McpServer.dll"]
