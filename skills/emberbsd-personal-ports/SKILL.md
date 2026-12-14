---
name: emberbsd-personal-ports
description: "Use when making or maintaining a personal EmberBSD application patch across upstream updates."
---

# Maintain a personal EmberBSD patch

Identify the behavior, application, repository, and acceptance case.
Read [personal patch operations](references/personal-ports.md).
Inspect the current release and owning recipe.
Keep upstream sources, shared adaptations, and personal changes identifiable.
For an independent application source tree, use the [SDK application workflow](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/applications.md#use-the-published-client).
Read the SDK [workflow and client limits](references/sdk-workspace.md).

Preserve source URLs, licenses, and integrity checks.
Record upstream and shared base revisions.
Keep unrelated user edits and the last usable version.
Make a focused personal patch through the owning recipe's mechanism.
Use the supported cross-build path and matching EmberBSD target sysroot.
Select tools by the [SDK tool selection policy](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/tool-selection.md).
Repair failures within that selection.
Use current shared dependency versions.
Adapt dependency builds to the current shared compilers and libraries.

Test ordinary behavior and a relevant failure case on the selected target.
If an update breaks the patch, diagnose and repair the changed source within scope; rebuild and rerun acceptance.
Add causal tests for logic or behavior fixes; trivial order, typo, or path fixes need none.
Retire a patch only when upstream meets the requested behavior.

Save patch hashes, intent, revisions, and test results in the selected personal repository.
Publish only to an authorized destination.
If `emberbsd-github` is available, use it.
Otherwise follow the repository's documented publication workflow.
Keep credentials and private data out of saved records.

A personal patch does not require a shared PR.
Use Ember-Agent-Skills for a shared contribution only when requested.
