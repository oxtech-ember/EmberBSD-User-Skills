# SDK application workflow

Read the [SDK application workflow](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/applications.md#use-the-published-client).
It defines the published client and application commands.

Darwin arm64 client 0.29 includes `app`.
Client 0.27 can run signed `fetch-artifact --artifact bootstrap-darwin-arm64-client` when current lists it.
Use the SDK's [signed artifact download procedure](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/sdk-client-install.md#download-one-release-artifact).
Do not clone SDK sources or claim publication before signed current lists the artifact.

Run `app deps` once to prepare dependencies. CMake and Meson always use SDK ccache.
Run `app vendor` for locked Cargo or Go dependencies.
Check `app vendor --help` before you refresh an existing directory.
Clients with refresh support keep one previous tree in `.ember-build/vendor.previous`.
Keep local edits under version control before another refresh.
With client 0.29, move the old directory aside before you run the command.
Then reuse local build state for offline iteration.

`app run` executes the program on the selected device.
Interactive debugging is outside the SDK scope. The SDK has no `app debug` command.
Use `app symbolize` to resolve device addresses against the matching local debug build.
See the SDK [client index](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/sdk-client.md#topics) for package and client procedures.
