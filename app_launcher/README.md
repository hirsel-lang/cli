# hirsel.ai/app_launcher

Use the `launcher` module in a standalone Hirsel program. It runs the packaged
runtime, supervises the application and replaces an approved release after
the application exits. The application controls when to check, download,
restart and confirm startup.

## Build the launcher

Bind this package as `up` with
`authority: [Dir, Clock, Tasks, Random, Net, Secret, HostExec]`. The HTTP client
uses Secret internally. No token, GitHub API access or external Exec policy
file is needed. Use a standalone build with `--grant Exec=host`. HostExec gives
the launcher the ability to start programs as the current OS user.

```hirsel
pub fn main(
    h: HostExec, c: Clock, tasks: Tasks, random: Random,
    parent: Dir, tmp: Dir, a: Args, n: Net,
) -> Result[(), Exit] waits {
    let rt = up.launcher.Runtime(temporary: tmp, clock: c, random, net: n, tasks)
    let cfg = up.launcher.config(
        "demo", "https://github.com/example/demo/releases", "demo-linux-x86_64",
        up.launcher.linux("demo-client", "demo-game"),
    )
    let mut argv: List[String] = list.new()
    for i in 0u64 .. args.len(a) {
        list.push(mut argv, string.from(option.unwrap(args.get(a, i))))
    }
    let code = up.launcher.run(h, rt, cfg, parent, "demo", "", "/opt/apps", argv)
    if code == 0 { Ok(()) } else { Error(Exit(status: code)) }
}
```

Bind the parent of the install with an absolute grant. Here the installer
has set the data home to `/opt/apps` and the managed path is `/opt/apps/demo`.
Pass actual HOME and XDG_DATA_HOME values as the two strings before argv.
Use an empty string for an unset variable. The launcher gets the absolute
parent from the grant. It cannot infer the running executable's path.
Use `--rebind-dir parent=ABS_PATH` when building for another install parent.

```text
DirView(
    path: "/opt/apps",
    read_only: false,
    rights: [ReadRoot, ReadLinkData, CreateLink, ClassifyExecutable,
             CreateExecutable, SetMode],
)
```

Grant the same temporary directory to both programs, normally `Dir("/tmp")`.
Grant Resolve, Connect and TLS with system trust for the release host and
its asset redirects. The test loopback origin is internal. Production
requests and every redirected asset request require HTTPS.

The default download limit is 512 MiB and the unpacked limit is 1 GiB.
The worker reads chunks, hashes them and reports progress while retaining
the bounded archive for validation. A TAR download also needs the inflated
bytes. Reserve at least `256 MiB + 2 * max_archive + 3 * max_unpacked` for
the worker in addition to the launcher's own budget. A 6 GiB build root
limit accommodates the defaults. This is a logical charge, not preallocated
resident memory. Set `asset` on a mutable AppConfig to select a different
filename ending in `.tar.gz`, `.tar.zst` or `.zip`. Set `hello_ms` to change the
60 second startup timeout.

## Bundle contract

| Layout | Install name | Runtime and image | Working directory |
| --- | --- | --- | --- |
| `linux("demo-client", "demo-game")` | demo | libexec/hirsel and libexec/demo-game | install root |
| `macos("Demo.app", "Demo", "demo-game")` | Demo.app | Contents/MacOS/libexec/hirsel and Contents/MacOS/libexec/demo-game | Contents/Resources |

The runtime receives `launcher run <absolute-image> -- <arguments...>`.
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
Both launcher and runtime must be executable. Use POSIX ustar/PAX, ordinary
GNU tar entries or ZIP. The extractor limits paths, link targets, duplicate
names, depth, expansion and entry count. For a relative symbolic link the
manifest hashes its target text. Linux checks the installed tree against
its manifest. macOS checks the installed signature with /usr/bin/codesign.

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
Leave the lock file in place. The directory renames are individually
atomic. Between the two renames the install name is absent. If the machine
stops there, an external copy of the launcher bound to the same parent can
recover the saved directory. A launcher inside the missing directory
cannot start itself. Keep both versions and the journal together.

The new launcher acknowledges the application's hello to the lock holder.
Startup failure or timeout restores the old directory and reports
`handoff` once. The next launch can settle an interrupted handoff. Recovery
checks recorded directory identities before deleting a backup.

Run the package laws from the workspace with

```sh
hirsel test app_launcher --all --grant Fs --grant Tasks --grant Clock --grant Net --grant Random
```
