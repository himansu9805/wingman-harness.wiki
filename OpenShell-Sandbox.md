# OpenShell Sandbox

> This page describes the OpenShell integration currently under development on `feat/openshell-sandbox`; it is not yet available on `main`.

Wingman can run approved command-tool calls on the host (the default) or inside an NVIDIA OpenShell sandbox. Model routing, memory, MCP servers, and the Wingman server still run outside the sandbox.

## Prerequisites

- OpenShell gateway and TypeScript SDK version **0.1.8**. Install the gateway using [NVIDIA's instructions](https://docs.nvidia.com/openshell/v0.1.8/about/installation). On macOS with Docker Desktop, enable **Settings → Resources → Network → Enable host networking** if the supervisor cannot reach the local gateway.
- A PostgreSQL database for durable sandbox ownership records.
- A gateway workspace exclusively controlled by Wingman. Restrict creation, replacement, policy changes, and deletion to Wingman's trusted operators and credentials. This is an operator-enforced requirement: OpenShell 0.1.8 executes commands by name and cannot atomically check the sandbox ID during execution.
- An image containing the commands to run, pinned by digest. The OpenShell sandbox runtime image is not the workload image; NVIDIA documents `nvcr.io/nvidia/base/ubuntu:24.04` as a workload starting point. Resolve the digest in your own registry before configuring it.
- GitHub Packages access to `@nvidia/openshell-sdk`, using an appropriate GitHub token with `read:packages`. Do not commit tokens to the repository.

## Configuration

Set these variables in the trusted backend environment:

```dotenv
COMMAND_EXECUTION_TARGET=sandbox
OPENSHELL_GATEWAY_URL=https://localhost:17670
OPENSHELL_WORKSPACE=default
OPENSHELL_EXCLUSIVE_WORKSPACE=true
OPENSHELL_SANDBOX_IMAGE=nvcr.io/nvidia/base/ubuntu@sha256:<workload-image-digest>
OPENSHELL_CA_CERT_PATH=/absolute/path/to/ca.crt
OPENSHELL_CLIENT_CERT_PATH=/absolute/path/to/client/tls.crt
OPENSHELL_CLIENT_KEY_PATH=/absolute/path/to/client/tls.key
```

For the official Homebrew installation, the certificates are under `~/.local/state/openshell/homebrew/tls/`. Use absolute paths: dotenv files do not necessarily expand `~`. Alternatively, configure `OPENSHELL_OIDC_TOKEN` where your gateway uses OIDC. Keep certificates, keys, and tokens private.

`OPENSHELL_EXCLUSIVE_WORKSPACE=true` acknowledges the operational requirement; it does not configure gateway permissions. Sandbox mode refuses to start without it. Select `COMMAND_EXECUTION_TARGET=host` to use the existing host executor. An unavailable gateway never causes a sandbox command to fall back to the host.

## Behavior and policy

Each originating conversation gets a durable sandbox identity, shared by its delegated tasks and scheduled runs. Existing sandboxes are reused after a restart; if the recorded sandbox is missing or its identity changes, Wingman fails closed and requires manual recovery. Sandbox commands run in `/tmp` in a Linux workload, with no automatic host repository mount or file synchronization. Host files, local services and the Docker socket are not made available. The host process environment is not forwarded to sandbox commands.

The initial policy permits writes only to `/tmp` and `/dev/null`, uses Landlock as a hard requirement, and defines no allowed network destinations. Commands and approvals show their execution target. Wingman command approval does not approve sandbox policy changes. Inspect effective policy and gateway settings before use; this setting does not sandbox host-side MCP servers or the Wingman process.

Command output is capped at 1 MiB. A canceled request or disconnected gateway does not prove the remote process stopped; do not automatically repeat a command whose outcome is unknown. The working directory and any files in the sandbox last only as long as the sandbox itself.

## Lifecycle and cleanup

Automatic sandbox deletion is disabled. OpenShell 0.1.8 does not provide an identity precondition on delete, so deleting by name could remove a replacement. Deleting a conversation or expiring a scheduled task therefore does not automatically remove its sandbox or its ownership record. An operator must inspect and manage retained resources using OpenShell, taking care to verify their identities and prevent concurrent changes. Do not silently recreate a missing recorded sandbox.

For the local service, `openshell status`, `openshell sandbox list`, and `openshell sandbox get <name>` help diagnose readiness and policy failures. If a sandbox fails to start, inspect its conditions and the gateway logs. The health of the gateway alone does not establish that sandbox execution is working.

## Integration testing

The opt-in integration test creates a new sandbox and deliberately leaves it and its database ownership record behind. Set the variables above, `OPENSHELL_EXCLUSIVE_WORKSPACE=true`, and `TEST_POSTGRES_CONNECTION_STRING` to a dedicated test database, then run `npm run test:openshell -w @wingman/core`. The test checks argument handling, filesystem and network restrictions, that a host-only sentinel is not forwarded, and a 30-second execution deadline. It assumes the NVIDIA Ubuntu workload image has `/bin/bash` and standard `/usr/bin` utilities. It is not part of the regular CI test suite.

New sandboxes request a limit of one CPU and 1 GiB of memory. Verify that the selected OpenShell compute driver enforces those limits; Docker Desktop enforcement was checked during development.
