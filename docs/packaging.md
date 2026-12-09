# Packaging and acceptance

The package uses the portable Agent Plugins and Agent Skills layout.
Root `plugin.json` is canonical.
The Codex, `.claude-plugin`, `.grok-plugin`, and Kimi files are client adapters.
They do not define an EmberBSD runtime or package manager.
The package contains two task selectors and nine task skills.
An unsupported phone starts a first port track.

Install each selected skill folder in full.
Keep its `SKILL.md`, references, `agents/openai.yaml`, and bundled icon together.
Retain the MIT license.
Preserve the user's application instructions.
References must resolve within their installed skill folder.
Refer to another skill by name.
Use its public source link when it is unavailable.

Codex plugin icons live in root `assets/`.
Each skill also contains its own icon under `assets/`.
See the [Codex path rules](codex.md#icon-packaging-lesson).
Read the [skill writing rules](skill-writing.md) before editing skill instructions.

## Local and native checks

```sh
ruby scripts/test-check-package.rb
ruby scripts/check-package.rb
ruby scripts/check-package.rb --codex
ruby scripts/check-package.rb --grok
```

The local checker validates package identity, versions, skill metadata, icons, links, and task layout.
The checker was adapted from Ember-Agent-Skills under MIT.
It is not a full schema validator.
The native check uses temporary Codex profiles.
It checks discovery and resolved plugin/skill icon paths through `plugin/read`.
It does not change saved settings or execute an agent.
Native discovery does not establish desktop icon rendering.
The Grok check uses a temporary `GROK_HOME` and a local copy of the Grok catalog.
Commit the candidate first. Grok installs the committed `HEAD`, not uncommitted files.
The check compares the installed version and the skills that `grok inspect --json` loads.

## Behavioral scenarios

After installing a candidate, exercise the [behavioral scenarios](../tests/scenarios.md).
Package checks and source review do not establish their runtime outcomes.
Record client, version, target, request, executed checks, and observed results for an actual run.
Git history keeps earlier check results; this document describes only current checks.
