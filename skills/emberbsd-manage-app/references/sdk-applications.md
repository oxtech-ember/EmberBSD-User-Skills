# SDK application workflow

Read the [SDK application workflow](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/applications.md#use-the-published-client).
It defines the published client and application commands.

Install the SDK with the [official bootstrap](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/bootstrap-client.md).
Check the selected client with `ember-sdk app --help` before using application commands.

Run `app deps` after you change package roots, target, required tools, or the selected provider.
It checks selected package databases and installs missing tools and packages.
Run `app vendor` after you change Cargo or Go dependency inputs.
Protect local changes before refreshing generated vendor data.
The current client uses SDK ccache for CMake and Meson.
Reuse local build state for ordinary offline iterations.

`app run` executes the program on the selected device.
Interactive debugging is outside the SDK scope. The SDK has no `app debug` command.
Use `app symbolize` to resolve device addresses against the matching local debug build.
See the SDK [client index](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/sdk-client.md#topics) for package and client procedures.
