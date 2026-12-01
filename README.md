# exp_app_store-ezpackage

The Exponential package (`.ezpkg`) of [se7enxweb/exp_app_store](https://github.com/se7enxweb/exp_app_store), the App
Store of the administration, for sites installed from packages (the setup wizard, the package servers).

- `packages/exp_app_store_extension/package.xml`: the package, its version (`1.0-0` for exp_app_store 1.0.0);
- `packages/exp_app_store_extension/ezextension/exp_app_store/`: the extension's tree at its release (without
  `.github`), with every file's md5 in `ezextension/extension-exp_app_store.xml`;
- `packages/build.sh`: builds `exp_app_store_extension.ezpkg`, reproducibly (the same commit, the same bytes).

The payload follows the extension: every release of exp_app_store updates this repository in the same step.
exp_app_store 1.0.0 is not released yet; the payload is the state shown for review (wave 1).

License: GNU General Public License v2.0 or later (packages/exp_app_store_extension/documents/LICENCE).
