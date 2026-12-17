# Code Delivery Framework

CDF is a Codex plugin with focused delivery skills and context hooks. It helps an
agent clarify material requirements, reuse existing project code, prefer small
changes, and verify results with fresh evidence. It does not replace Codex
permissions, approvals, or sandboxing.

Version `2.1.0` is defined in `[project].version` in `pyproject.toml`. The
`2.1.0` tag marks the 2.1.0 release; `master` contains that release plus
post-release test and documentation fixes.

## Requirements

- Python 3.11+ (`.python-version` pins 3.14; development and tests use 3.14).
- A Codex client with native plugin support and Python available on its PATH.
- POSIX is supported for local lifecycle checks. Windows and untested clients
  are not verified.

## Install

CDF is installed as one plugin, `code-delivery-framework`, with 14 standard
skills and three context hooks. Clone the repository and build a local
marketplace:

```sh
git clone https://github.com/churakovra/code-delivery-framework.git
cd code-delivery-framework
mkdir -p build/marketplace/.agents/plugins
python3 scripts/package_cdf_plugin.py --output build/marketplace/cdf-plugin
cp templates/cdf-marketplace.example.json build/marketplace/.agents/plugins/marketplace.json
codex plugin marketplace add "$PWD/build/marketplace" --json
codex plugin add code-delivery-framework@cdf-local --json
```

To check out the `2.1.0` release tag instead of `master`, use
`git clone --branch 2.1.0 https://github.com/churakovra/code-delivery-framework.git`.

Notes:

- The packager creates a new output directory; it does not install or enable the
  plugin. `--codex /absolute/path/to/codex` selects a specific Codex client.
- Use `--with-operator` when building if you also want the optional
  `cdf-model-calibration` skill. Old `--profile portable` and
  `--profile desktop-controlled` flags remain aliases, and `--with-learning` is
  a deprecated no-op because teaching and explanation are now standard skills.
- The canonical manifest uses root `plugin.json` and
  `extensions.com.openai.hooks`, with a compatibility overlay that points to
  the same hook file. Some known clients ignore hooks when a root manifest is
  present; the packager detects those clients and emits a compatibility-only
  layout with the same identity.
- If an older `code-delivery-framework-desktop` plugin is enabled, remove it
  explicitly before using this plugin. CDF never changes other installations.

Restart Codex, then review and trust the three hook commands in `/hooks` (or
Settings > Hooks / Review hooks in the desktop app). Installation does not
grant hook trust. Without trusted hooks, skills remain available on demand
(including `$cdf`), but the ongoing context hooks are not delivered.

```sh
python3 scripts/cdf.py doctor --target "$PWD" --runtime --json
```

Doctor reports installation, skill discovery, hook declarations, trust, context
emission, and any selected plugin history separately. Pass
`--plugin-data /path/to/plugin/data` and optionally `--session-id ID` to inspect
specific bounded history. `READY_NOT_EXECUTION_PROOF` means the local setup is
ready; it does not prove that a model received context or applied a skill. See
[installation and removal](docs/installation.md) for update, recovery, and
uninstall steps.

## What is included

### Standard skills

The plugin ships 14 standard skills:

| Area | Skills |
| --- | --- |
| Kernel | `cdf` |
| Requirements and research | `cdf-requirements`, `cdf-codebase-research`, `cdf-architecture` |
| Implementation | `cdf-backend`, `cdf-frontend`, `cdf-ui-design`, `cdf-debugging` |
| Quality and delivery | `cdf-testing`, `cdf-verification`, `cdf-code-review`, `cdf-documentation` |
| Conversation | `cdf-explain`, `cdf-teach` |

`cdf` handles interaction intent and delivery depth. Explanation, teaching,
research, review, and planning use read-only investigation; implementation
requests may edit the project within the user's authority. Specialists own
their specific methods and can be loaded directly or routed by the kernel.

Optional extra:

- `cdf-model-calibration` helps review role and task model/effort policies. It
  is excluded unless the plugin is built with `--with-operator`, and is never
  selected implicitly during routine work.

### Context hooks

`SessionStart` (including startup, resume, clear, compact, and fork),
`UserPromptSubmit`, and `SubagentStart` emit deterministic context through one
Python standard-library handler. The handler does not classify prompts, read
source or transcripts, call models or network services, load every skill, or
grant permissions.

After emitting context, the handler may append allowlisted event, session,
time, and context-hash metadata to native `PLUGIN_DATA/events.jsonl` (mode
0600, about 1 MiB maximum). It stores no prompts, model answers, source, tool
arguments, or transcripts. Missing or full history does not block context
emission.

Ask naturally, for example: "Add order export using the existing access rules."
Or invoke the kernel explicitly with `$cdf`. No mandatory plan file, JSON
checkpoint, subagent, or global AGENTS policy is required.

## Optional tools and profiles

[subskills.catalog.json](subskills.catalog.json) lists optional community or
research skills with triggers, provenance, and local fallbacks. It is
informational and does not install or load anything. Check it with:

```sh
python3 scripts/cdf.py integrations list
python3 scripts/cdf.py integrations plan codebase-memory-mcp
```

Review source, license, and runtime compatibility before installing any
candidate separately.

[policies/model-routing.example.toml](policies/model-routing.example.toml) is
an advisory policy example for model/effort candidates, worker budgets, and
fallbacks. It cannot change a running agent's configuration.

### Optional native agent profiles

[policies/native-agents.example.toml](policies/native-agents.example.toml)
contains example entries for `cdf_explorer`, `cdf_reviewer`, and
`cdf_diagnostician`. The labels `budget`, `balanced`, and `quality` are
selection names, not measured rankings. The plugin does not install these roles.

```sh
python3 scripts/cdf.py profile --target /path/to/project --policy policies/native-agents.example.toml --dry-run --json
python3 scripts/cdf.py profile --target /path/to/project --policy policies/native-agents.example.toml --check --json
python3 scripts/cdf.py profile --target /path/to/project --policy policies/native-agents.example.toml --apply --json
python3 scripts/cdf.py profile --target /path/to/project --policy policies/native-agents.example.toml --rollback --dry-run --json
```

`--dry-run` is offline. `--check` queries the native model catalog and whether
agents are enabled; `available_advertised` does not prove a role loaded or ran.
`--apply` checks capabilities again, installs native TOMLs, and reports
`configured` with `runtime_routing: NOT_OBSERVED`. Unknown model/effort pairs
block setup; no silent fallback is applied.

Project trust stays under Codex and user control. CDF does not grant trust or
rewrite `config.toml`. Setup refuses leftover legacy CDF manifests in the same
scope and unowned differing role files, preserves user files, and uses
recoverable transactions. `--rollback` removes only role files created by this
setup and its receipt; it does not restore a previously applied profile. Use
`recover` if an operation was interrupted. Never apply profiles globally without
explicit authorization.

## Development and verification

```sh
python3 scripts/validate_cdf.py
python3 scripts/cdf.py validate --offline --json
python3 -m unittest discover -s tests
```

The offline validation commands check the skill inventory, frontmatter,
catalog provenance, templates, and source records. The unit test suite uses
temporary directories and fake or deterministic evaluation adapters; it makes no
network or model calls. Tests that exercise the native plugin manager require a
`codex` executable on PATH and are skipped if it is absent. Pinned migration
tests use local Git history and skip when those historical commits are not
available; a normal full clone includes them.

To probe skill and hook discovery in a temporary home without a model call:

```sh
python3 scripts/check_cdf_discovery.py --codex /path/to/codex
```

This installs the plugin in a temporary home and calls native `skills/list` and
`hooks/list`. It checks enabled skills, icon paths, hook counts, and trust
status without granting trust.

See [architecture and contribution guide](docs/architecture.md) and the
[evaluation protocol](evals/README.md). Evaluation cases are prompts and
rubrics, not claims of success; fake adapters and static checks test mechanics
only.

## Limitations

- Skills and hooks guide a model; they are not a security boundary. Codex
  permissions, approvals, and sandbox settings remain authoritative.
- Hooks require explicit trust. Without trusted hooks, skills still work on
  demand, but persistent context is not delivered. Discovery, installation,
  context emission, and method application are separate claims.
- No live model evaluation, broad behavioral acceptance, or comparative quality
  or cost result has been established. Manual behavioral testing remains open.
- Native profile routing has only narrow runtime evidence. A configured role is
  not proof that it loaded or executed.
- Known hook-discovery compatibility was observed on Codex CLI
  `0.167.0-alpha.4.1` and `0.169.0-alpha.11.1`; CI also runs plugin packaging
  and installation tests with `@openai/codex@0.178.0`. Locally those tests use
  the installed `codex` and skip when it is absent. Other client versions,
  Windows, and Desktop error/warning rendering are unverified.
- The evaluation runner executes trusted adapters and fixture code locally; it
  does not provide an OS sandbox for untrusted code.

## License

License: not chosen yet.

[sources.json](sources.json) and [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES)
record research provenance and third-party notices for adapted material.
