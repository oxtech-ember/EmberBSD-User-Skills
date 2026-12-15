# SDK workspace for personal builds

Install the SDK with the [official bootstrap](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/bootstrap-client.md).
Use the selected SDK prefix's own `bin/ember-sdk`.

For a new path, use the SDK's [qualified copy procedure](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/distribution.md#qualify-relocation-and-host-platforms).
Run the copied client's `installed` command once before using its tools.
This applies to a newly prepared SDK with the current shared layout.
Legacy archives may have different relocation limits.
Keep an unqualified archive at its current path or install a fresh bootstrap.
Do not move package databases while SDK processes use them.

Use the shared Ports export under the selected SDK’s `var/cache` directory.
Set `EMBERBSD_CACHE_ROOT` when you need another shared cache location.
Keep work directories separate for each project and target.
Reuse compatible outputs by the SDK [input key](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/input-keys.md).
Moving the workspace preserves the key. Host LLVM binaries, ABI and build settings can change it.

## Application workflow

Follow the SDK [application workflow](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/applications.md#use-the-published-client).
Run `app deps` after you change package roots, target, required tools, or the selected provider.
Run `app vendor` after you change Cargo or Go dependency inputs.
Protect local changes before refreshing generated vendor data.
The current client uses SDK ccache for CMake and Meson.
The SDK has no `app debug` command or on-device debugger.
Use `app symbolize` to resolve device addresses against the matching local debug build.
