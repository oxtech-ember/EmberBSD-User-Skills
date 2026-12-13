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
