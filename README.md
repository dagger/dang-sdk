# dang-sdk

A Dagger module for managing Dagger modules that use the built-in Dang SDK.

It implements the SDK provider interface used by `dagger module init`,
`dagger module client`, and `dagger generate`.

It uses the engine's native `Workspace` and `ModuleSource` APIs directly.

## Install

From your workspace root:

```sh
dagger module install github.com/dagger/dang-sdk
```

The install registers the module as the `dang` SDK.

## Create A New Module

Create a module with the CLI:

```sh
dagger module init dang --name my-module
```

By default the module is created under `.dagger/modules/<name>/`. Pick a
different location with `--path`:

```sh
dagger module init dang --name my-module --path some/dir/my-module
```

`module init` writes `dagger-module.toml` and the minimal `main.dang` template.
The engine records the scope in `dagger.toml`. Generated modules require Dagger
v1.0.0-beta.3 or later by default.

The template is an SDK scope setting. The only current value is `minimal`:

```sh
dagger module init dang --name my-module --template minimal
```

Use `--fat` to also write `dagger.json` for older engines:

```sh
dagger module init dang --name my-module --fat
```

Later generation creates or removes `dagger.json` when the effective `fat`
setting changes. A native module never has `dagger.json`, with or without
`--fat`.

See [Collections](docs/collections.md) to write a module with dynamic keys,
item lookup, batch functions, and key changes.

## Generate Scope Files

The engine calls `generateScope` for each recorded Dang scope:

```sh
dagger generate
```

The SDK creates files only when a module has no `dagger-module.toml`. It keeps
existing module source during later generation.

A module that requires Dagger v1.0.0-beta.34 or later gets a native manifest.
The required version is the `dagger` version of the module's `dang.toml`, or
else its `engineVersion`. A new module requires the running engine's version.
A native manifest has only `name`. The module's `dang.toml` declares its Dagger
version and its dependencies, which keep their configured names, and
generation removes `dagger.json`:

```toml
# dagger-module.toml
name = "ci"
```

```toml
# dang.toml
dang = "2.5"

[imports.Dagger]
dagger = "v1.0.0-beta.34"

[imports.Dagger.modules.prefs]
source = "../prefs"
```

A module whose manifest sets `source` or `disableDefaultFunctionCaching`, or
whose `include` reaches outside the module directory (such as `../shared/**`),
keeps the legacy runtime, because a native manifest supports none of them.
Generation prints the field that blocks the change. A native manifest has no
`include`: the engine loads only the module directory.

Other modules get the legacy runtime: `engineVersion` and `[runtime] source =
"dang"`. dang-sdk v1.1.0 wrote a native manifest with `[entrypoint] kind =
"native"`. Generation turns it into a manifest with only `name` when the module
requires Dagger v1.0.0-beta.34 or later. Generation turns any native module that
requires an earlier version back into a legacy one:

- `dagger-module.toml` loses `[entrypoint]` and gets `engineVersion` from the
  `dagger` version of `dang.toml`, `[runtime] source = "dang"`, and the
  dependencies of `dang.toml` under their configured names.
- `dang.toml` loses its `modules` tables. It keeps its `dagger` version and its
  `dang` version, which becomes "2.5" when it declares none.

## Manage Module Clients

The built-in Dang runtime has no generated client files. This SDK stores the
complete client set as module dependencies: in `dang.toml` for a native module,
or in `dagger-module.toml` for a legacy one. Module code calls a client's
constructor, such as `prefs()`, in either case.

Add, list, update, or remove a module client with the standard commands:

```sh
dagger module client add <module>
dagger module client list
dagger module client update
dagger module client rm <module>
```

## Direct Module Helpers

The module keeps direct helpers for legacy `dagger.json` modules. For a native
module, the helpers read and write `dang.toml` instead. Calls that return a
`Changeset` show the diff and ask for confirmation.

List dependencies:

```sh
dagger call dang-sdk mod --path my-module deps list
```

Add:

```sh
dagger call dang-sdk mod --path my-module \
    deps add --source github.com/some/module
```

Add with a custom local name. A native module needs a name for each
dependency:

```sh
dagger call dang-sdk mod --path my-module \
    deps add --source github.com/some/module --name alias
```

Remove by name or source:

```sh
dagger call dang-sdk mod --path my-module deps remove --name alias
```

Update one remote dependency, or all of them:

```sh
dagger call dang-sdk mod --path my-module deps update
dagger call dang-sdk mod --path my-module deps update --name some-dep
```

## Manage The Required Engine Version

```sh
# Read the version pinned in dagger.json
dagger call dang-sdk mod --path my-module engine required

# Pin to a specific version
dagger call dang-sdk mod --path my-module engine require --version 0.20.8

# Pin to the engine version you're currently running
dagger call dang-sdk mod --path my-module engine require-current

# Pin to the latest release the engine knows about
dagger call dang-sdk mod --path my-module engine require-latest
```

For a native module, `require`, `require-current`, and `require-latest` write
the `dagger` version of `dang.toml`. They refuse a version before
v1.0.0-beta.34, which cannot load a native module.

See [`dang-sdk.dang`](./dang-sdk.dang) for the full type surface.

## Test

Run the e2e module with:

```sh
dagger -m .dagger/modules/e2e check
```
