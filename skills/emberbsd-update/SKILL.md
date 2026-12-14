---
name: emberbsd-update
description: "Use when updating an installed EmberBSD system, selecting signed OS sets, or choosing between OS and package updates."
---

# Update an installed EmberBSD system

Identify the installed system and the requested update.
Use the same procedure on physical machines and VMs.

1. Read `ember-update status` and `ember-update history`.
   Identify the last checked release, the running slot and any kernel hold.
2. For unattended updates, check `ember_update=YES` and the reboot policy in `/etc/rc.conf`.
   Use the installed profile to identify the available storage and boot operations.
3. For an authorized update, run `ember-update` as root without arguments.
   It checks the signed selection, installs it and restarts at once when the new slot needs a restart.
4. On a two-slot system, verify confirmation or rollback in the history after the restart.
   Check the running kernel, network, application and local settings.
5. On a single-root system, use the profile's installer for an OS upgrade.
   Verify installed packages with the package client.

For a full update, record the running kernel and the base revision from `/etc/release`.
Use `ldd` on a dynamically linked base program to locate libc.
Resolve its path on the device and compare the implementation with the signed base for the installed profile.
For a static base, record the static linkage.
If that base is unavailable, report the installed base revision, libc, and package update result separately.

If the command is absent, identify the installed release and follow its documented upgrade or recovery route.
For an application, use `emberbsd-manage-app`.
Use the hardware profile for boot files or recovery.
Report the release, the installed result and any outstanding boot verification.

[Native update commands](https://github.com/oxtech-ember/EmberBSD/blob/main/usr.sbin/ember-update/README.md) · [Update architecture](https://github.com/oxtech-ember/EmberBSD-Docs/blob/main/modules/updates.md)
