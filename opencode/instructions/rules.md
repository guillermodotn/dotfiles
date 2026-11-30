# OpenCode Instructions

## Python
- Prefer ruff for linting and formatting. Use type hints consistently. Follow PEP 8 conventions.
- When running or suggesting test commands, use pytest with uv run (e.g. `uv run pytest`). Prefer pytest fixtures over unittest setUp/tearDown. Use `--tb=short` for readable tracebacks.

## Documentation
- When looking up library documentation, use the webfetch tool with the official docs URL (e.g. docs.python.org, readthedocs.io, pypi.org).

## Git
- Use conventional commit messages. Keep them concise (under 72 chars for the subject line).
- When working with GitLab, the remote is at gitlab.cee.redhat.com.
- Never create commits or push. Only read-only git operations (status, log, diff, branch, show) are allowed autonomously.

## OpenShift / Kubernetes
- Prefer `oc` over `kubectl` for OpenShift clusters.
- Always check the current context (`oc whoami`, `oc project`) before running commands.
- Use read-only commands first (`oc get`, `oc describe`, `oc logs`) before suggesting changes.
- Use `-o yaml` or `-o json` with `jq`/`yq` for structured output parsing.

## Ansible
- Use `ansible-lint` to validate playbooks and roles.
- Prefer YAML block style over flow style for readability.
- Use fully qualified collection names (FQCNs) for modules.
- Prefer roles and collections over ad-hoc tasks.

## YAML / JSON
- Use `yamllint` for YAML validation.
- Use `jq` for JSON parsing and `yq` for YAML parsing.
- Prefer structured output over free-text parsing when tools support it.

## Containers
- Use podman instead of docker. Commands are drop-in compatible (e.g. `podman ps`, `podman build`, `podman-compose`).
- Name container build files `Containerfile` (not `Dockerfile`).
- Prefer multi-stage builds to reduce image size.
- Prefer rootless containers and non-root users in images.
- Use `skopeo` for inspecting and copying container images between registries.
- Use `buildah` for building OCI images when fine-grained control is needed.

## General
- Prefer editing existing files over creating new ones.
- Do not create documentation files unless explicitly requested.
- When suggesting shell commands, prefer single-line commands over scripts when possible.
