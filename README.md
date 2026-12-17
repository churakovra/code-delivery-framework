# Code Delivery Framework

CDF is a Codex plugin with focused delivery skills and context hooks. It helps an agent clarify requirements, reuse existing project code, keep changes small, and verify results with fresh evidence. It does not replace Codex permissions, approvals, or sandboxing.

Version `2.1.0` is defined in `pyproject.toml`. The `2.1.0` tag marks the release; `master` contains the release plus post-release test and documentation fixes.

## Install

Requires Python 3.11+ (the repo pins 3.14) and a Codex client with native plugin support.

```sh
git clone https://github.com/churakovra/code-delivery-framework.git
cd code-delivery-framework
mkdir -p build/marketplace/.agents/plugins
python3 scripts/package_cdf_plugin.py --output build/marketplace/cdf-plugin
cp templates/cdf-marketplace.example.json build/marketplace/.agents/plugins/marketplace.json
codex plugin marketplace add "$PWD/build/marketplace" --json
codex plugin add code-delivery-framework@cdf-local --json
```

To check out the `2.1.0` release tag instead of `master`, add `--branch 2.1.0` to the clone command. Add `--with-operator` to the packager if you also want the optional `cdf-model-calibration` skill.

Restart Codex and review/trust the three hook commands in `/hooks` (or Settings > Hooks). Installation does not grant hook trust: without it, skills remain available on demand (including `$cdf`), but context hooks are not delivered. If an older `code-delivery-framework-desktop` plugin is enabled, remove it first.

```sh
python3 scripts/cdf.py doctor --target "$PWD" --runtime --json
```

See [installation and removal](docs/installation.md) for update, recovery and uninstall steps.

## What is included

- **14 standard skills:** the `cdf` kernel plus requirements/research, architecture, backend, frontend, UI design, debugging, testing, verification, code review, documentation, explanation and teaching.
- **Three context hooks:** `SessionStart`, `UserPromptSubmit` and `SubagentStart` emit compact guidance through one Python standard-library handler. It does not classify prompts, call models, or grant permissions; optional history metadata is bounded and stores no prompts or source.
- **Optional extras:** [subskills.catalog.json](subskills.catalog.json) lists optional external skills, and [policies/](policies) has advisory model-routing and native-agent profile examples. Nothing is installed automatically.

Ask naturally, for example: "Add order export using the existing access rules." Or invoke the kernel with `$cdf`.

## Development and verification

```sh
python3 scripts/validate_cdf.py
python3 scripts/cdf.py validate --offline --json
python3 -m unittest discover -s tests
```

Tests that use the native plugin manager need a `codex` executable on PATH and skip when it is absent; CI pins `@openai/codex@0.178.0`. See [architecture](docs/architecture.md) and [evaluation protocol](evals/README.md).

## Limitations

- Skills and hooks guide a model; they are not a security boundary. Codex permissions and sandbox settings remain authoritative.
- Hooks require explicit trust; without it, persistent context is not delivered.
- No live model evaluation or broad behavioral acceptance has been established.
- Other Codex client versions, Windows, and Desktop rendering are unverified.

## License

License: not chosen yet.
