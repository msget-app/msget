# MSGET: self-hosted iMessage for AI agents

[MSGET](https://msget.app) is self-hosted iMessage for AI agents and automations. It runs your own Apple Account as a persistent service in Docker or Podman, on hardware you control, and serves it to your tools as an iMessage MCP server. There is no Mac left running: a Mac is needed once, to create a hardware profile, and can be switched off after activation.

This repository holds MSGET's setup and operator tools: an agent skill that runs guided onboarding, MacSpec (the macOS hardware-profile exporter), the release-image verification key, and operator how-to docs. The MSGET service itself ships only as container images on [Docker Hub](https://hub.docker.com/r/msget/msget-app).

- Website: [msget.app](https://msget.app)
- Check that you qualify first: [msget.app/get-started/](https://msget.app/get-started/)
- The MCP interface in detail: [msget.app/imessage-mcp-server/](https://msget.app/imessage-mcp-server/)
- Install: the [Docker Hub guide](https://hub.docker.com/r/msget/msget-app) has the Compose file and exact commands.
- Before you upgrade, check the [changelog](https://msget.app/changelog/) and [back up your local state](docs/backup-and-deletion.md#backup).

## What MSGET does

- **Your own Apple Account.** MSGET signs in to your iMessage account, not a shared or managed line. For messaging customers at scale from managed lines, a managed iMessage API is the better fit.
- **No Mac left running.** The messaging core runs in containers on a Linux host you control, so it keeps running when a laptop sleeps. A genuine physical Mac (macOS 11 or later) is needed once, to create the hardware profile with [MacSpec](#macspec).
- **Interfaces you enable.** One messaging core serves MCP over Streamable HTTP, JSON-RPC over TCP for OpenClaw-compatible apps, and a BlueBubbles-compatible gateway for Hermes Agent.
- **Permissions you set.** MCP tools sit in four grants (reading, sending, mutations, destructive) that you switch on or off in the dashboard.
- **A boundary you can inspect.** Message contents pass between your deployment and Apple, not through MSGET's hosted services. Those services handle account access, Apple activation, and relay work, through a stateless broker that makes 29 fixed operations. Run `msgetctl privacy check` to inspect it. See [how it works](https://msget.app/how-it-works/).

Activation access is free while MSGET is in beta.

## iMessage MCP server

Most iMessage MCP servers run on a Mac that stays signed in. MSGET moves the messaging core off the Mac.

MSGET serves MCP over Streamable HTTP at `/mcp` on container port `8742`. With the Docker Hub guide's loopback mapping, the endpoint is `http://localhost:8742/mcp`. In Claude Code:

```sh
claude mcp add --transport http msget http://localhost:8742/mcp
```

Any MCP client that accepts a Streamable HTTP URL can connect. A stdio-only client needs a stdio-to-HTTP bridge to the running service; do not start a second MSGET process.

An agent gets 25 iMessage tools, such as `imessage_list_chats`, `imessage_get_history`, `imessage_wait_for_messages`, `imessage_send`, `imessage_send_attachment`, `imessage_send_poll`, and `imessage_tapback`. Tools outside the grants you allow return an error. The endpoint does not authenticate clients, so keep port `8742` on loopback or a private route. The full tool list is at [msget.app/imessage-mcp-server/](https://msget.app/imessage-mcp-server/).

## Before you start

Set up takes real prerequisites. Check [msget.app/get-started/](https://msget.app/get-started/) before you start containers that cannot activate:

- A Linux host with Docker Engine and Compose, or Podman, that you control.
- One-time access to a genuine physical Mac for MacSpec. A VM or Hackintosh profile does not work.
- A suitable Apple Account: prefer an existing spare account that has already signed in to iMessage, with Advanced Data Protection and Contact Key Verification turned off. Activation is not guaranteed.

MSGET is not a full BlueBubbles Server replacement: its gateway targets Hermes Agent. It is for one owner and one deployment, not for managed customer messaging.

## Agent skill

`skills/msget` is an [Agent Skills](https://agentskills.io) package. It teaches a coding agent to deploy MSGET's two-service Docker Compose or rootless Podman topology and drive onboarding as a guided loop — account sign-in, the Apple verification challenge, interface setup — through `msgetctl`.

Install from this repo with any Agent Skills installer:

```sh
npx skills add msget-app/msget
```

or point the installer at `https://github.com/msget-app/msget/tree/main/skills/msget`. Without an installer, copy `skills/msget` into your agent's skills directory.

## MacSpec

Export your Mac's hardware identifiers as a Base64 configuration for MSGET — the `APPLE_HARDWARE_PROFILE` that onboarding asks for when no hardware configuration is ready.
The macOS product version and build are pinned to 26.5.1 (`25F80`).

Requires macOS 11+ (Apple Silicon or Intel). No developer tools needed — download the prebuilt universal binary from the latest release:

```sh
curl -fsSL https://github.com/msget-app/msget/releases/latest/download/macspec -o macspec && chmod +x macspec && ./macspec
```

Copy the single output line into MSGET's hardware configuration input. Keep it private: it contains device identifiers.

For diagnostics, run `HWINFO_DEBUG=1 ./macspec`. Errors go to stderr.

Alternatively, run from source without cloning. This requires Apple's Command Line Tools (`xcode-select --install` if missing), which include Swift and the macOS SDK:

```sh
curl -fsSL https://raw.githubusercontent.com/msget-app/msget/main/MacSpec.swift | xcrun swift -
```

## Verifying release images

`msget-image.pub` is the public key for MSGET's signed release indexes and SBOM attestations. The [Docker Hub guide](https://hub.docker.com/r/msget/msget-app) has the full procedure; fetch the key with:

```sh
curl -fsSLO https://raw.githubusercontent.com/msget-app/msget/main/msget-image.pub
```

The key lives in this repo so any rotation is visible in git history.

## Operator docs

- [Network isolation: Standard and Docker Strong](docs/network-isolation.md) — firewall the core away from MSGET's hosted services.
- [Capturing the broker's traffic](docs/traffic-capture.md) — watch hosted-service traffic yourself with your own CA.
- [Backup, restore, and deletion of local state](docs/backup-and-deletion.md) — what is on disk, and how to remove it.

## Reporting problems

[Open an issue](https://github.com/msget-app/msget/issues/new/choose) for a bug or a feature request. Issues are public: the bug form lists what to remove first (message text, phone numbers, email addresses, Apple IDs, secrets and the hardware profile). Include the error's `code` and `data.reason` when a request fails; they contain no personal data.

Report security problems privately, as [SECURITY.md](SECURITY.md) describes.
