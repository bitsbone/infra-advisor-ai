---
title: Maintainer Invariants
description: Cross-cutting rules that prevent security, routing, schema, and observability regressions
docType: maintainer
audience:
  - contributor
maturity: stable
verifiedOn: 2026-08-27
---

Most style choices are enforced by each language's formatter, linter, project file, and tests. This page records the smaller set of project invariants that are easy to violate across service boundaries.

For routine language and repository conventions, see [Development conventions](/infra-advisor-ai/development/conventions/).

## Protect configuration and user data

- Required server-side configuration must fail clearly when absent. Do not hide a missing credential behind a production-like default.
- Keep privileged keys, connection strings, JWT secrets, private endpoints, and real user data out of source control and documentation.
- Browser and mobile client identifiers may be public only when their provider explicitly designs them for distribution. They are not substitutes for privileged API or application keys.
- Treat prompts, responses, attachments, and user identifiers as potentially sensitive telemetry. Capture the minimum needed for the experiment and document the boundary.
- Create Kubernetes Secrets from ignored local configuration or a secret manager. Checked-in manifests should contain references or obvious placeholders only.

## Preserve public ingress behavior

The UI nginx configuration is the cluster's public routing layer. Cluster services remain internal unless nginx exposes a route for them.

When adding or changing a public subpath, verify all of these together:

1. `services/ui/nginx/default.conf.template` routes the prefix to the correct Kubernetes Service.
2. The upstream either understands its base path or nginx deliberately strips the prefix.
3. Streaming routes disable buffering and allow sufficient timeouts.
4. The UI image is rebuilt because the nginx template is copied into that image. Upstream hosts use `${K8S_NAMESPACE}`, which the container renders at start, so the same image serves the prod and dev namespaces.
5. Administrative surfaces have the intended access control before reaching nginx.

Test the public route as well as the service directly. A localhost or ClusterIP response cannot reveal prefix rewriting, buffering, or external authentication failures.

## Keep service contracts explicit

- Python and .NET implementations are learning alternatives, not assumed replicas. Preserve intentional differences and document parity only where behavior is meant to match.
- Update callers, tests, and docs together when an HTTP, streaming-event, MCP-tool, or persistence contract changes.
- Use the live MCP schemas as the complete tool contract. The documentation's [tool catalog](/infra-advisor-ai/services/mcp-tools/) explains selection and domain boundaries rather than duplicating every field.
- Preserve source dataset field names at ingestion boundaries. Map them into internal models only in an explicit transformation layer.
- Kafka messages should carry stable, versionable payloads. The current evaluation-result stream is operational telemetry, not a substitute for the evaluation systems described under [Evaluations](/infra-advisor-ai/llm-engineering/evaluations/managed/).

## Make telemetry answer a question

Instrumentation should establish a useful relationship, such as request → agent run → model call → tool call, rather than maximize event volume.

- Keep `service`, `env`, and `version` consistent enough to correlate signals.
- Use bounded tags for metrics; do not turn prompts, IDs, or arbitrary errors into metric tags.
- Mark errors on the span that owns the failing operation and retain enough context to identify the boundary.
- Do not claim browser RUM, APM, and Agent Observability sessions are correlated unless the implementation propagates and records the relevant identifiers.
- Verify instrumentation in the Datadog product surface it is meant to populate.

The Python and .NET paths intentionally differ. See [Instrumentation paths](/infra-advisor-ai/llm-engineering/instrumentation/paths/) before copying an approach between runtimes.

## Respect deployment ownership

- Application workloads use the `infra-advisor` namespace; Kafka and Datadog have dedicated namespaces.
- GHCR packages are public and pulled anonymously. Do not add a GHCR pull secret: an expired or rejected token blocks every rollout that lists it, while the old pods keep serving and hide the failure.
- Set CPU requests from observed usage (for example, the 30-day peak of `kubernetes.cpu.usage.total`) rather than guesses. Requests reserve node capacity whether or not they are used, and a rollout needs room for its replacement pods.
- `make deploy-k8s` and the Datadog Operator workflow have separate ownership. Do not assume one installs the other.
- Azure owns the resources inside the AKS node resource group. Change their desired behavior through AKS, Bicep, or Kubernetes—not by editing node resources directly.
- Check the current Makefile and manifests before using commands copied from historical notes.

## Keep container images patchable

Datadog Cloud Security scans every image the cluster runs, so a Dockerfile's runtime stage is what gets reported.

- Runtime stages run the distro's package upgrade (`apt-get upgrade -y` on Debian and Ubuntu, `apk upgrade --no-cache` on Alpine) so a rebuild picks up OS security fixes that landed after the base tag was published.
- Python images bind-mount `uv` for the `uv sync --frozen` step (`RUN --mount=from=ghcr.io/astral-sh/uv:latest,...`) instead of copying it into the image. The `uv` binary is a build tool; shipping it adds its compiled Rust crates to the scanned image.
- Pin a transitive dependency directly (for example, a `PackageReference` or a `uv lock --upgrade-package` bump) only to reach a patched release, and say which advisory it addresses next to the pin.

## Document the learning, not the patch

A feature change should improve the public learning experience when it changes a durable behavior, concept, experiment, or verification path. It does not automatically justify a new page or a fixed page template.

Use [Documentation approach](/infra-advisor-ai/agent-guides/documentation/) to select an appropriate content shape and to distinguish learner material from maintainer history.
