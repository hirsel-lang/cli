# hirsel.ai/app_launcher

Use the `launcher` module in a standalone Hirsel program. It runs the packaged
runtime, supervises the application and replaces an approved release after
the application exits. The application controls when to check, download,
restart and confirm startup.

## Build the launcher

Bind this package as `up` with
`authority: [Dir, Env, Clock, Tasks, Random, Net, Secret, HostExec, Stderr]`. The HTTP
client uses Secret internally. Build a standalone executable with
`--grant Exec=host`. HostExec lets the launcher start programs as the current
OS user. No token, GitHub API access or external Exec policy file is needed.

This entry works for both layouts. Use the same binary after moving the
installation, renaming its outer directory or adding a symlink on PATH.

```hirsel
pub fn main(
    h: HostExec, c: Clock, tasks: Tasks, random: Random,
    parent: Dir, tmp: Dir, vars: Env, a: Args, n: Net, err: Stderr,
) -> Result[(), Exit] waits {
    let rt = up.launcher.Runtime(temporary: tmp, clock: c, random, net: n, tasks)
    let releases = "https://github.com/example/demo/releases"
    let cfg = if target.os == target.Macos {
        up.launcher.config(
            "demo", releases, "demo-macos-arm64",
            up.launcher.macos("Demo.app", "Demo", "demo-game"),
        )
    } else {
        up.launcher.config(
            "demo", releases, "demo-linux-x86_64",
            up.launcher.linux("demo-client", "demo-game"),
        )
    }
    let mut argv: List[String] = list.new()
    for i in 0u64 .. args.len(a) {
        list.push(mut argv, string.from(option.unwrap(args.get(a, i))))
    }
    let code = up.launcher.run(h, rt, cfg, parent, vars, argv, err)
    if code == 0 { Ok(()) } else { Error(Exit(status: code)) }
}
```

Use these program grants on Linux. For macOS, set `up: 3` and use
`Dir("/private/tmp")` because `/tmp` is a symlink there. Grant the application
the same temporary directory. Adjust the network grants for your release
host and its asset redirects. Every production request requires HTTPS.

```text
grants: Some([
    HostExec, Clock, Tasks, Random, Stderr,
    InstalledDirView(
        up: 1,
        read_only: false,
        rights: [ReadRoot, ReadLinkData, CreateLink, ClassifyExecutable,
                 CreateExecutable, SetMode],
    ),
    Dir("/tmp"),
    Env(["HOME", "XDG_DATA_HOME"]),
    Args,
    Net(Resolve("github.com")),
    Net(Resolve("release-assets.githubusercontent.com")),
    Net(Connect(cidr: "0.0.0.0/0", first_port: 443, last_port: 443)),
    Net(Connect(cidr: "::/0", first_port: 443, last_port: 443)),
    Net(Tls("github.com 443-443 System")),
    Net(Tls("release-assets.githubusercontent.com 443-443 System")),
]),
```

`up` counts directories above the real executable's directory. One level
above `demo/demo-client` and three above `Demo.app/Contents/MacOS/Demo` both
select the install parent. The writable view covers that parent, including
siblings used for staging. No `--rebind-dir` or install path is needed.

`ReadRoot` allows `std.dir.root(parent)` to read the canonical parent and
`host.executable_relative` to return the components beneath it. The launcher
uses the first component as the actual install name and verifies the rest
against the configured launcher path. The current directory and argv cannot
select an installation. HOME and XDG_DATA_HOME only determine eligibility
for updates. Either variable may be unset.

The default download limit is 512 MiB and the unpacked limit is 1 GiB.
The worker reads chunks, hashes them and reports progress while retaining
the bounded archive for validation. A TAR download also needs the inflated
bytes. Reserve at least `256 MiB + 2 * max_archive + 3 * max_unpacked` for
the worker in addition to the launcher's own budget. A 6 GiB build root
limit accommodates the defaults. This is a logical charge, not preallocated
resident memory. Set `asset` on a mutable AppConfig to select a different
filename ending in `.tar.gz`, `.tar.zst` or `.zip`. Set `hello_ms` to change the
60 second startup timeout.

## Terminal updates

Run the installed launcher with `--update` alone. It never starts the
application. It prints the resulting installed tag to stderr and exits 0
after a successful update or when no newer version exists. A refused update
prints the reason to stderr and exits 1. Extra arguments yield exit 2.

Use `up.launcher.update(h, rt, cfg, parent, vars)` for the same operation
without terminal output. It returns `Result[String, String]` with the
installed tag or the failure reason. Both modes use the interactive
launcher's release lookup, download, SHA-256 verification, staging checks,
install lock and journaled exchange. The terminal commits the verified
exchange immediately. On entry it recovers a confirmed swap or rolls back
an interrupted, unconfirmed swap before checking for updates.

## Bundle contract

| Layout | Install name | Runtime and image | Working directory |
| --- | --- | --- | --- |
| `linux("demo-client", "demo-game")` | demo | libexec/hirsel and libexec/demo-game | install root |
| `macos("Demo.app", "Demo", "demo-game")` | Demo.app | Contents/MacOS/libexec/hirsel and Contents/MacOS/libexec/demo-game | Contents/Resources |

By default the packaged runtime provides services and receives
`launcher run <absolute-image> -- <arguments...>`. For a macOS image built
as a standalone executable with its own grants, opt in before calling `config`.

```hirsel
let mut layout = up.launcher.macos("Demo.app", "Demo", "demo-game")
layout.standalone_image = true
let cfg = up.launcher.config("demo", releases, "demo-macos-arm64", layout)
```

In this mode HostExec starts the absolute image directly in `Contents/Resources`
with only the forwarded arguments and, for supervised launches, the update
channel. Keep the executable runtime in the archive for staging and mark
the image executable too. Both modes use the same signature checks, update
protocol and restart handling. Linux always uses the runtime.

Finder's `-psn_*` arguments are removed on macOS. Help, headless, capture
and already channelled launches bypass the updater. `run` returns the child
exit code, 128 plus the signal, or 127 for launch failure.

On Linux, manage only the prefix under XDG_DATA_HOME or HOME/.local/share.
On macOS, manage the named app under /Applications or HOME/Applications.
A missing or invalid VERSION means dev. A valid release elsewhere is
portable. A managed location with insufficient write access is protected.

Publish an HTTPS releases base with a latest redirect to its own
`tag/vMAJOR.MINOR.PATCH[-prerelease]` and assets under `download/<tag>/`.
SHA256SUMS.txt must name the exact platform archive once. The archive's
top directory is `config.bundle`. Include a second SHA256SUMS.txt there,
covering every installed file except the manifest itself. For macOS, prefix
installed names with `Demo.app/`. Store VERSION in the working directory.
Both launcher and runtime must be executable. Use POSIX ustar/PAX, GNU tar
including LongLink path records or ZIP. The extractor limits paths, link targets, duplicate
names, depth, expansion and entry count. For a relative symbolic link the
manifest hashes its target text. Linux checks the installed tree against
its manifest. macOS checks the installed signature with /usr/bin/codesign.

For offline checks, call `up.launcher.validate_bundle(empty, cfg, tag, data)`
after verifying the archive digest. Pass the archive bytes and a fresh,
empty writable directory with the same file rights as the install parent.
This returns `Result[(), String]` and applies the updater's extraction,
executable, version and manifest checks. It leaves the staging directory
for the caller to inspect and remove, including after a failure.

## Application protocol

An interactive launch appends `--update-channel <32 lowercase hex digits>`.
Use atomic file replacement in the mode 0700 directory
`<temporary>/<prefix>-update-<token>`. Begin with `1 hello` after real startup.
Write one line per request to `request`, increasing the sequence number.

```text
2 check
3 update v1.2.3
4 restart v1.2.3
```

`download` also starts an update. `cancel` withdraws restart consent and
discards staging. Wait for the matching `ready` reply to restart before
exiting. The last request is read even on a quick exit. Read `status` as

```text
<seq> <state> <kind> <installed|-> <available|-> <done> <total> <reason|->
```

`parse_request`, `parse_status` and `status_line` expose the wire codec.
Empty tag fields in memory correspond to dashes on disk.
`valid_tag`, `compare_tags`, `managed_path`, `classify`, `paths`, `interactive` and `arguments`
are available for consumers that need to inspect individual decisions.

## Replacement and recovery

Coordinate other installers on the sibling `.<prefix>-install.lock` file and
refuse to replace an install with a pending `.<prefix>-update.journal`.
Leave the lock file in place. The updater records both directory identities,
moves the verified tree to a unique sibling, then calls `host.exchange_dir`
once. Linux uses `RENAME_EXCHANGE` and macOS uses `RENAME_SWAP`. If the
filesystem refuses the exchange, the old install stays live. Rollback uses
the same atomic operation, so the install name always exists.

On the next interactive launch, the lock holder checks the journal against
the live and sibling directory identities. If the old tree is live it
discards abandoned staging. If the new tree is live it waits for the
application's hello, or accepts an already recorded confirmation, before
removing the old tree. Startup failure or timeout exchanges the old tree
back and reports `handoff` once. Recovery refuses unexpected identities.
Keep the journal, staging directory and swap sibling together until recovery
finishes.

Run the package laws from the workspace with

```sh
hirsel test app_launcher --all --grant Fs --grant Tasks --grant Clock --grant Net --grant Random
```
