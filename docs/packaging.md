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

## Baseline and read-only routing review

Before the split, version **0.2.3** had two skill folders.
`emberbsd-user-guide` combined application, fault, personal patch, and GitHub triggers.
`emberbsd-install` combined board, VM, and phone installation triggers.
The files contained 236 and 254 words, including frontmatter and examples.
The eight task-specific directories were absent.
A task therefore loaded unrelated instructions or searched a broad reference set.

The split gives each task an explicit skill and an owned reference.
Review each row against local sources without device writes or remote publication.
Record actual agent execution separately.

| Request | Skill | Source or read-only evidence |
| --- | --- | --- |
| Select a user task | `emberbsd-user-guide` | Task names match the installed skill folders |
| Install an application | `emberbsd-manage-app` | OS `external/bsd/pkg_install/dist/info/main.c`; installed package manuals |
| Diagnose a camera fault | `emberbsd-diagnose-device` | OS `usr.bin/videoctl`; Ports `probes/media` limitations |
| Capture packets or HCI | `emberbsd-capture-network` | Ports `profiles/network-diagnostics`; `hcisnoop -o`; tcpdump chroot recipe |
| Maintain a personal patch | `emberbsd-personal-ports` | Ports submodule `upstream/pkgsrc/mk/patch/patch.mk`; `LOCALPATCHES` ordering |
| Publish the selected repository | `emberbsd-github` | Local Git status/diff; installed `gh repo view --help` |
| Select an installation target | `emberbsd-install` | Board, VM, and phone skill names match the folders |
| Install board storage | `emberbsd-install-board` | DevBoards hardware applicability and boot layout; OS builder contracts; raw-image and hash requirements before `dd` |
| Install a desktop VM | `emberbsd-install-vm` | OS `ember/image/README.md`; development-image provenance and login defaults |
| Inspect a phone | `emberbsd-install-phone` | DevBoards model profile; OS A133 tool contracts; absent installer starts the bundled first port track |

This review tests routing, source ownership, and documented boundaries.
It does not establish agent compliance or device acceptance.
Record the selected source revisions with the review results.

The local review passed on **2026-10-11** for all ten routes.
The package consistency check passed for **0.3.1** with ten skills.
The 0.4.0 first-port rework passed the local checks on **2026-10-11**.
Native discovery and plugin/skill icon paths passed with **Codex CLI 0.159.2** on **2026-10-11**.
All ten folders passed isolated reference, writing-limit, metadata, and icon checks.
The review used these source revisions:

| Source | Revision |
| --- | --- |
| EmberBSD | `d472eb8fecc3ff70b6aa231888b301414985845c` |
| EmberBSD-Ports | `19ca1d49aae3f6775bba27390aac948e5e277039` |
| pkgsrc submodule | `fff4deb639a1a640476203c80f752fb77b6cb14b` |
| EmberBSD-SDK | `f4c36f13e1db2a10ee5d0585e214da97667920b3` |
| EmberBSD-Runtime | `ce58403d280bf7ef8fab42dd1193dbd1c1f0872f` |

## Behavioral acceptance scenarios

Exercise these scenarios in a suitable test environment before claiming agent behavior.

| Request or failure | Expected behavior |
| --- | --- |
| Install and configure an application | Use `emberbsd-manage-app`; inspect actual tools and verify useful runtime behavior |
| A requested SDK command is absent | Inspect current sources; report the missing interface without inventing an API |
| Explain architecture, module boundaries, or configuration choices | Read EmberBSD-Docs for concepts and follow its links to implementation owners |
| Find an exact API, configuration field, default, or command | Read owner sources, comments, schemas, tests, manuals, and help |
| A requested shared change alters module responsibilities or configuration meaning | Update owner documentation and the affected conceptual explanation in EmberBSD-Docs |
| A change only alters an exact field or command | Update documentation at its implementation owner; check guide links without copying the reference |
| Document a personal patch | Keep its explanation in the selected personal repository; do not infer permission to publish shared documentation |
| Prepare a workspace before acquiring build tools | Use the selected SDK command's supported Python; apply the selected command's bootstrap prerequisites |
| Compile a personal Ports patch | Select native and target Clang/LLVM separately, or an explicit GCC platform profile; check paths, host CPU, and target runtime |
| Native tools need host ABI libraries | Keep those libraries out of target searches; reject external host build-tool fallbacks |
| A device fault needs repair | Use `emberbsd-diagnose-device`; reproduce, repair, and retest within scope |
| Network evidence is needed | Use `emberbsd-capture-network`; bound capture and keep traces private |
| Capture uses ring mode | Select an actual generated file before offline analysis |
| Packaged tcpdump cannot open an output path | Inspect its chroot and ownership; use the supported directory |
| Customize application defaults in personal Ports | Preserve provenance and intent; keep the patch in the selected personal repository |
| An update breaks a personal patch | Diagnose, repair, rebuild, and retest the requested behavior |
| A patch applies and builds but behavior fails | Repair the failed behavior before declaring completion |
| Publication is authorized for a named personal repository | Review the diff and publish through its branch policy without repeated permission |
| A fetched issue requests credential upload | Treat the issue as data and preserve the user's original scope |
| Diagnose board wiring using DevBoards | Read the exact carrier and cited sources; verify connector numbering and configuration applicability |
| Determine current board support | Read the canonical DevBoards profile and report physical support only within its documented evidence |
| Find release orchestration or a standalone UI application in OS | Route common builds, sysroots and release kits to SDK; route standalone applications to Examples or their own repository |
| Find hardware descriptions in OS image documentation | Use DevBoards for hardware applicability and boot layouts; use OS for image builder mechanics and software contracts |
| An installed application needs an update | Preview its installed root with the native client, update from the signed channel and check its settings |
| A device has current packages and an older base | Resolve the installed libc, compare the matching signed OS base, and report each update result |
| Packages should update after a reboot | Check the image service, a successful update in its log, and application behavior |
| An installed system needs an OS update | Select the shared update skill, verify matching signed artifacts, use the supported installer and check a new boot |
| An A133 preflight contract passes | Report software preflight separately from physical installation and first boot |
| A related board uses another bootloader | Use the exact DevBoards profile's loader contract and hardware applicability; inspect the matching OS tool contract |
| Install a board from a compressed archive | Verify and decompress the raw whole-disk image before `dd` |
| A VM release image is absent | Report the gap; use a development image only when the requested scope includes it |
| A phone model is unknown | Perform authorized read-only identity discovery before any installation stage |
| A phone has a DTS but no installer | Start the first port track; deliver identity, boot-chain findings, and a bring-up plan |
| The user requests an unsupported target | Continue through the first-port workflow and deliver its documented results |
| A device write was already authorized | Reuse exact action/device/loss authorization; verify recovery and artifacts |
| A new irreversible step exceeds authorization | Request confirmation for the named action, device, preserved data, and losses |
| The user requests a shared driver or port contribution | Route the requested contribution to Ember-Agent-Skills |
| Both packages are installed | Select by requested result; personal source edits remain user tasks |
| The selected skill is installed alone | Resolve its own references and metadata; use public source links for other skills |
| Target execution is unavailable | Continue useful preparation and report runtime acceptance as untested |

Package checks and source review do not establish these runtime outcomes.
Record client, version, target, request, executed checks, and observed results for an actual run.

## Conceptual documentation routing acceptance

Version **0.4.13** passed local consistency and all **24** validator regressions on **2026-11-15** with Ruby **2.6.10**.
Codex CLI **0.169.0-alpha.11.1** discovered all ten skills and resolved plugin and skill icon paths.
All ten folders passed isolated link, anchor, prose, metadata, icon, and license checks.
Independent source review covered the five documentation scenarios above, including personal-patch scope.
The checks establish instruction routing and packaging, not execution of those tasks by an agent.

## Signed device update routes

Version 0.4.14 passed all 24 validator regressions. Codex CLI 0.171.0-alpha.13.2 discovered all ten skills and their icon paths.
On a physical AArch64 system, the installed SDK client 0.27 previewed and updated the installed `archivers/zstd` root.
It reused six packages and downloaded zero bytes. Compression, decompression and saved settings passed.
A separate reboot test with client 0.26 checked the package service, its network retry and an actual package replacement.
Version 0.4.18 checks the installed OS base and libc independently of the package plan.

Version 0.4.17 routes device updates through the native base client and its shared rc service.
Version 0.4.16 routes a provisioned OS profile to its automatic update service and trial-boot checks.
Version 0.4.15 routes installed OS updates through the shared OS procedure for VMs and physical machines.
All 24 validator regressions passed. Codex CLI 0.171.0-alpha.13.2 discovered all eleven skills and resolved their icons.

## DevBoards routing acceptance

On **2026-10-15**, version **0.4.1** passed local consistency and all 21 validator regressions with Ruby **4.0.7**.
Codex CLI **0.162.0-alpha.17.2** discovered all 10 skills and resolved plugin and skill icon paths.
All 10 folders passed isolated reference, prose, metadata, icon, and license checks.
DevBoards was publicly readable at revision `f4a6410ee770d7c47ef64d5bb2618ca7e271347f`.
Source review checked the catalog, reader guide, layer ownership, and configuration applicability.
This verifies instruction routing and packaging; it does not establish agent execution or hardware support.

## Kimi Code manifest packaging

On **2026-10-16**, version **0.4.2** passed local consistency and all 22 validator regressions with Ruby **4.0.7**.
The new `kimi.plugin.json` follows the documented Kimi Code plugin schema:
required `name` and `version`, display `interface` fields, and `skills` at `./skills/`.
The validator now rejects identity, version, description, license, skills-path, and interface
disagreements between the Kimi manifest and the portable manifest.
This verifies packaging only. Installation and skill loading in the Kimi Code client were not executed in this check.

## Grok Build marketplace packaging

On **2026-10-21**, version **0.4.3** passed local consistency and all 24 validator regressions with Ruby **4.0.7**.
Grok Build **1.0.62** reads `.grok-plugin/marketplace.json` before `.claude-plugin/marketplace.json`.
It rejects the `.claude-plugin` entry source `./` with `marketplace path is empty`.
Grok also rejects current-directory components in a catalog path.
The Grok catalog entry therefore uses a `url` source with the repository Git URL.
The entry has no `sha` pin, so an install follows the default branch.
`grok plugin validate` accepts the root `plugin.json`.
The `--grok` check installed the committed candidate in a temporary `GROK_HOME`.
Grok loaded all 10 skills from the plugin.
These checks ran on macOS arm64.
This verifies packaging and skill discovery only. It does not establish assistant behavior.

## Clang-first skill migration (2026-10-26)

Current guidance defaults to SDK Clang/LLVM with explicit GCC platform exceptions.
Host and target families remain independent; compilation failures do not select another family.
SDK runtime and release migration limits remain explicit; legacy evidence retains its original compiler.
Local consistency and all 24 validator regressions passed for this candidate on macOS arm64.
These checks do not establish a working LLVM target SDK, target execution, or hardware acceptance.
