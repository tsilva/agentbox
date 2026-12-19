<p align="center">
  <img src="./logo.png" alt="agentbox" width="420" />
  <br />
  <!-- repo-tagline:start -->
  <strong>⚡ Full autonomy. Explicit boundaries 🛡️</strong>
  <!-- repo-tagline:end -->
</p>

<p align="center">
  <a href="https://github.com/tsilva/agentbox/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/tsilva/agentbox/ci.yml?branch=main&amp;label=CI" alt="CI workflow status on main" /></a>
  <a href="https://github.com/tsilva/agentbox/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT license" /></a>
</p>

Agentbox runs Claude Code or Codex inside Docker without permission prompts. Choose which project files the agent can change and whether it can reach the network.

## Get started

Direct mode gives the agent write access to project files and outbound network access. Start with a trusted checkout at a path without symlinks. Git metadata stays read-only and host Git credentials are unavailable.

Requires Docker running, Git, curl, Perl, and `jq`. Signed prebuilt images also require Cosign.

```bash
curl -fsSL https://raw.githubusercontent.com/tsilva/agentbox/main/install.sh | bash -s -- --runtime claude
```

Replace `claude` with `codex` to install Codex. The installer prefers verified prebuilt images and builds locally when no release index exists. See the [installation guide](docs/guide.md#installation-and-setup) for local builds and optional Python tools.

Reload your shell, then run:

```bash
cd /path/to/project
agentbox init    # configure access and approve the plan locally
agentbox         # launch with the saved settings
```

`init` requires an interactive terminal and saves `.agentbox.json` at the repository root. Authenticate with your host Claude/Codex login or the selected provider's API key.

The agent opens in your project with the access you approved. Use `agentbox inspect` to check the effective permissions. Session history is temporary.

For read-only host mounts, use `agentbox review`. To disable networking and authentication too, use `agentbox offline shell`.

See [access modes and broker billing](docs/guide.md#commands-and-access-modes), [staged edits](docs/guide.md#staged-edits) and [isolation limits](SECURITY.md).

## License

[MIT](LICENSE)
