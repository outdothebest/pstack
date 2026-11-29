# pstack for Codex

Codex adaptation of Lauren Tan's [pstack](https://github.com/cursor/plugins/tree/main/pstack), distributed from [outdothebest/pstack](https://github.com/outdothebest/pstack). The MIT license and upstream attribution are preserved.

## Install

In a Codex CLI with `codex plugin` support, register the marketplace and install pstack.

```sh
codex plugin marketplace add outdothebest/pstack
codex plugin add pstack@outdothebest-pstack
```

For a local checkout, pass its absolute repository root to `codex plugin marketplace add`. In Codex in the ChatGPT desktop app, open the local checkout as a project, restart the app so it loads the repo's marketplace, and select `outdothebest-pstack` in the Plugins Directory. Install and enable `pstack` there. See the [OpenAI guide to local marketplaces](https://developers.openai.com/plugins/build/plugins#how-local-marketplaces-work).

After installation, start a new chat. Type `$` and select `pstack:poteto-mode` from the skill picker. Use the name shown by your client if its picker displays a different name.

```text
$setup-pstack
$poteto-mode reproduce the bug, fix its cause, and show the regression check.
$poteto-help which workflow fits this task?
```

Most skills retain upstream's explicit invocation policy. `setup-pstack` retains automatic discovery. A workflow can still read another bundled skill directly. Codex's `agents/openai.yaml` records the policy; Cursor frontmatter fields are removed.

## If the skill is missing

1. Check the client that owns the chat. In CLI, run `codex --version` and `codex plugin --help`. If the plugin command is unavailable, update Codex to a version with plugin support. In desktop, check the app version and whether the project's marketplace appears in the Plugins Directory. For a remote or managed session, check plugin availability in that environment.
2. In CLI, run `codex plugin marketplace list`. If `outdothebest-pstack` is missing, register it using the install command above. If registration fails, record the command error and check Git access to the repo. You can also register a local checkout that contains `.agents/plugins/marketplace.json` and `harness/pstack-codex/`.
3. Run `codex plugin list --marketplace outdothebest-pstack` and look for `pstack@outdothebest-pstack` with status `installed, enabled`. If it is missing or uninstalled, check that the marketplace points to the intended checkout or Git snapshot, then run the install command. If it is disabled, enable it in the client's plugin management UI or check any applicable plugin policy.
4. Start a new chat after enabling the plugin, even if the skill picker updated in an open chat. If the skill is still missing, restart the client and try a fresh chat from the intended project. In that chat, select `pstack:poteto-mode` and ask it to read the Codex adapter and the [autonomous-run playbook](skills/poteto-mode/playbooks/autonomous-run.md) and report their headings. The expected headings are `pstack in Codex` and `Autonomous run`.
5. If this still fails, report the client and version, the marketplace and plugin status, whether a fresh chat shows the skill, and the error or failed file read. Redact credentials and private paths.

On Linux, Codex CLI 0.169.0 and 0.172.0 both installed pstack from a local checkout. GitHub installation also passed on 0.172.0. App Server listed zero pstack skills before installation and 58 afterward. A local model-request probe confirmed that `$poteto-mode` loaded the skill body in a new chat. A chat opened before installation could list the new skill but still failed to load its body. The installed Codex adapter and playbook were both readable at their bundled paths. The original macOS desktop chat's version, installation status, and refresh behavior remain unverified.

## What changes in Codex

Read [the adapter](docs/harness/codex.md) for tool mappings and limitations. All skill entry points load it, including standalone skills. Models and reasoning effort inherit the parent by default. `$setup-pstack` writes role preferences to `${CODEX_HOME:-~/.codex}/pstack/models.toml`; it never overwrites Codex's global configuration. Native subagents are used only when available and allowed. Parallel writers need explicit isolation.

There is no assumption that Codex supplies Cursor Custom Modes, `/loop`, team-kit commands, multi-vendor models, or cloud VMs. Existing playbooks remain useful, with the adapter's replacements. The [upstream guide](docs/guide/README.md) is included as a workflow reference; its Cursor UI and model instructions are historical and the Codex adapter takes precedence.

Cursor's Benny automation pack is not installed. `make-bot-ui` reports the missing webhook provider and requires a supported integration before building dependent features. Recurring tasks use the current Codex automation tools only when explicitly requested. A skill never grants permission to publish, merge, deploy, or delete user work.

Bundled executable helpers retain their upstream prerequisites. PR watching needs Bun and authenticated `gh`; its bootstrap installs dependencies from the bundled lockfile. Statechart rendering needs a supported JavaScript runtime (for example Node 22.18 or later in the 22.x series), Java, and the TLA+ tools JAR for live model checks. These helpers are optional; installation and skill discovery do not run them. Tests requiring a real TLC checker skip when `TLA2TOOLS` is unset.

## Maintenance

The fork retains the complete `cursor/plugins` history and unrelated plugins. Maintained upstream files stay under `pstack/`; Codex-specific source lives under `codex/`. The installable tree at `harness/pstack-codex/` is generated. Do not edit that tree or installed cache files directly.

```sh
node scripts/generate-pstack-codex.mjs
node scripts/generate-pstack-codex.mjs --check
node --test scripts/test/pstack-codex.test.mjs
```

Regenerate after editing either source, then commit the generated result together with its source. The existing Cursor and Claude Code packages keep their own manifests and generation checks. No scheduled jobs or user configuration are created by installing this package.

## Included workflows
