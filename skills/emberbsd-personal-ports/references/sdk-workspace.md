# SDK workspace for personal builds

On macOS, the default SDK prefix is `/opt/emberbsd`.
Use its own `bin/ember-sdk` after installation.

For a new path, use the SDK's [qualified copy procedure](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/distribution.md#qualify-relocation-and-host-platforms).
Run the copied client's `installed` command once before using its tools.
This applies to a newly prepared SDK with the current shared layout.
It does not promise relocation of older archives such as Darwin 0.27.
Keep older installations at their current paths or install a fresh bootstrap.
Do not move package databases while SDK processes use them.

Use the shared Ports export under the selected SDK’s `var/cache` directory.
Set `EMBERBSD_CACHE_ROOT` when you need another shared cache location.
Keep work directories separate for each project and target.
Reuse compatible outputs by the SDK [input key](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/input-keys.md).
Moving the workspace preserves the key. Host LLVM binaries, ABI and build settings can change it.

## Application workflow

Read the SDK [application workflow](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/applications.md#use-the-published-client).
Darwin arm64 client 0.30 includes `app` and supports refresh of existing Cargo and Go `vendor/` trees.
Client 0.29 cannot source-install through the current Ports controller.
Update with the signed standalone client or install a fresh bootstrap in a new empty prefix.
Follow the SDK application workflow for the commands.
Client 0.27 can also run signed `fetch-artifact --artifact bootstrap-darwin-arm64-client` when current lists it.
Do not clone SDK sources or claim publication before that check.
Run `app deps` once. CMake and Meson always use SDK ccache.
Run `app vendor` for locked Cargo or Go dependencies. Client 0.30 retains one previous tree during refresh.
The SDK has no `app debug` command or on-device debugger.
Use `app symbolize` to resolve device addresses against the matching local debug build.
