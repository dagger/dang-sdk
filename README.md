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

`module init` writes `dagger-module.toml`, the generic Dang entrypoint, and the
minimal `main.dang` template. The engine records the scope in `dagger.toml`.
This SDK and the modules it generates require Dagger v1.0.0-beta.34 or later.

The template is an SDK scope setting. The only current value is `minimal`:

```sh
dagger module init dang --name my-module --template minimal
```

A generated module has no `dagger.json`. The `fat` setting has no effect.

See [Collections](docs/collections.md) to write a module with dynamic keys,
item lookup, batch functions, and key changes.

## Generate Scope Files

The engine calls `generateScope` for each recorded Dang scope:

```sh
dagger generate
```

The SDK writes the starter `main.dang` only when a module has no
`dagger-module.toml`. It keeps existing module source during later generation.

Every module gets a manifest that names the generic Dang entrypoint directory,
`internal/dagger/entrypoint`, in the module's code directory:

```
ci/
  dagger-module.toml
  dang.toml                     the module's dependencies
  main.dang                     the module's code
  internal/dagger/entrypoint/
    dang.toml                   the Dang and Dagger versions
    entrypoint.dang             written once, then yours
```

```toml
# dagger-module.toml
name = "ci"

[entrypoint]
kind = "dang"
source = "internal/dagger/entrypoint"
```

```toml
# dang.toml
dang = "2.5"

[imports.Dagger]
dagger = "v1.0.0-beta.34"

[imports.Dagger.modules.prefs]
source = "../prefs"
```

`entrypoint.dang` forwards the module's types and calls to the engine, which
runs `main.dang` as it runs a native module, and its `sources` returns the
files the module loads. Both `dang.toml` files require
the Dagger version this SDK targets; the entrypoint's one sets the Dang and
Dagger versions of the module's code too.

Generation migrates a module with `[entrypoint] kind = "native"` or a legacy
`[runtime]` to this layout, whatever version it requires, and removes
`dagger.json`. Dependencies keep their configured names. A legacy `source`
subdirectory stays the code directory: its manifest names
`src/internal/dagger/entrypoint`, and the module's `dang.toml` goes in `src`.

Generation writes `entrypoint.dang` only when it is missing. Its `sources`
reads the module directory, plus what the legacy `include` patterns that reach
outside the module directory (such as `../shared/**`) name. Edit `sources` to
add or remove files. When the rest of the file differs from what this SDK
generates, generation says so and leaves the file alone: delete the file to
regenerate it. `disableDefaultFunctionCaching` has no equivalent, and
generation drops it with a message.

## Manage Module Clients

The built-in Dang runtime has no generated client files. This SDK stores the
complete client set as module dependencies in the module's `dang.toml`. A
client goes to the `dang.toml` nearest to where the command runs: from a
module's `internal/dagger/entrypoint` directory, it goes to the entrypoint's
`dang.toml`, and only the entrypoint sees it. Code calls a client's
constructor, such as `prefs()`.

Add, list, update, or remove a module client with the standard commands:

```sh
dagger module client add <module>
dagger module client list
dagger module client update
dagger module client rm <module>
```

## Direct Module Helpers

The module keeps direct helpers for legacy `dagger.json` modules. For a native
module, or one with a Dang entrypoint, the helpers read and write `dang.toml`
instead: the one nearest to the module's code directory, as the engine reads
it. Calls that return a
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
v1.0.0-beta.33, which cannot load a native module.

See [`dang-sdk.dang`](./dang-sdk.dang) for the full type surface.

## Test

Run the e2e module with:

```sh
dagger -m .dagger/modules/e2e check
```
