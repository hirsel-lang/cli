# hirsel.ai/cli

Parse command-line arguments and write help, errors, tables, prompts, and
Bash completions in Hirsel. The parser follows clap 4's rules where they
apply. The package uses `std@1` and pins `hirsel.ai/markdown@1`.

Add the package with a ceiling for the capabilities its public functions
can reach. Your program grants capabilities at launch.

```sh
hirsel add github:hirsel-lang/cli --allow Dir,Clock,Stdout,Stderr,Stdin,Env,Args
```

Use `cli.spec` and `cli.parse` for arguments, `cli.config` for flat startup settings
from flags and environment variables, `cli.envelope` for JSON results and
`cli.progress.start` for progress updates.

## Spec

A `Spec` is an arena. `cli.spec(name, about)` starts one, `cli.root(s)` names its root command and
`cli.sub(mut s, at, name, about)` adds a subcommand. Each declarer takes `(mut s, at: Cmd, ...)` and
returns a handle, which is the index of its slot:

| declarer | handle | reads |
|---|---|---|
| `switch`, `negatable` | `Switch` | `--name`, and for `negatable` also `--no-name` |
| `count` | `Count` | `-v` given n times, up to 255 |
| `value` | `Value` | `--name <V>` |
| `integer` | `Int` | `--name <N>`, a signed 64-bit integer |
| `choice` | `Choice` | `--name <V>`, one of a fixed list |
| `many` | `Many` | `--name <V>`, given any number of times |
| `arg` | `Arg` | the next positional word |
| `rest` | `Rest` | every remaining positional word |

`cli.bind_env(mut s, variable)`, `cli.default_to(mut s, text)`, `cli.require(mut s)` and
`cli.global(mut s)` change the flag declared last. A spec that cannot be read unambiguously fails
when it is built: a short name that is a digit (it would read as a negative number) or not an
ASCII letter, `-h`, `-V`, `--help` or `--version` (they are built in), a name declared twice on one
command or under a global flag, a name with a byte other than `A-Z`, `a-z`, `0-9`, `_` and `-`, a
default that is not an integer or not one of the choices, a required positional after an
optional one, or a positional after a rest positional. Long help headings are not offered.

## Parsing

`cli.parse(s, a, source, max_errors)` returns `Run(Matches)`, `Help(Cmd)`, `Version` or
`Failed(Failure)`. `cli.parse_words(s, words, source, max_errors)` does the same for a
command line already split into words, without the program name. Words are read left to right:

- `-vvq` is a cluster; in a cluster a flag that takes a value takes the rest of the word, so
  `-ofile`, `-o=file` (one `=` is dropped) and `-qofile` give `file`, and `-oq` gives `q`.
- `--out=x` and `--out x` give `x`; `--out=` gives the empty value.
- A value starting with `-` must be attached (`--out=-x`), except `-` itself and, for an integer
  flag, a number by clap_lex's `is_number` (`--level -5`). `--out -q` where `-q` is a flag leaves
  `--out` without a value and reads `-q`.
- `--` ends the flags; every later word is positional. A lone `-` is positional.
- Giving a switch or a value twice, or a switch and its negation, is `Repeated`; a count goes on
  counting. A global flag has one value whichever command it is given after.
- A word is a subcommand when it names one before any positional of its command. An unknown
  word where only a subcommand fits is `UnknownCommand`, which stops the scan. Other problems are collected, at most `max_errors`,
  then `More(n)`.
- A flag not on the line takes its environment variable, then its default. An unset, empty or
  denied variable counts as unset; a variable that is not UTF-8 is `Invalid`. A switch reads
  clap's boolish values (`y`, `yes`, `t`, `true`, `on`, `1` and their negatives).
- `-h` and `--help` give `Help` for the command reached; `-V` and `--version` give `Version` on
  the root of a spec with a version.

## Values

`cli.switch_of`, `cli.is_on`, `cli.count_of`, `cli.value_of`, `cli.int_of`, `cli.choice_of`,
`cli.many_of`, `cli.arg_of`, `cli.rest_of` and `cli.command_of` read `Matches`; text comes back as
a view into them. An accessor fails when its handle's slot is out of range or of another kind. A
handle of the same kind from another spec cannot be told apart and reads that slot.

## Errors

`cli.report(s, failure)` writes clap's message for a refused command line: each problem on a line
starting `error: `, then the usage of the command reached and `For more information, try
'--help'.`. Missing flags and positionals share one `the following required arguments were not
provided:` list, and `More(n)` reads `n more errors were left out`. An unknown flag, value or
subcommand gets clap's tip: the candidates whose Jaro similarity (strsim 0.11.1) is above 0.7,
the best one for a flag or a value, every one from lowest to highest for a subcommand. An
unknown flag with no suggestion, on a command with positionals, gets the tip to pass it after
`--`. Text from the command line is written through `term.sanitize`.

## Help

`cli.usage(s, at)` is the line `Usage: git add [OPTIONS] <PATH>...` and `cli.help(s, at,
term_w)` the page of a command for a terminal `term_w` columns wide: its about, its usage, then
`Commands:`, `Arguments:` and `Options:`. Options list the command's own flags, then the global
flags of the commands above it, then `-h, --help` and, on the root of a spec with a version,
`-V, --version`. A flag's help ends with `[env: NAME]`, `[default: x]` and `[possible values:
a, b]`. The help column is two spaces past the widest name in its section; help wraps at the
terminal's width, and a section whose name column takes over 40% of the width while a help would
not fit beside it puts every row's help on the next line, indented 10, as clap does.

## Completion

`cli.bash_completion(s)` is a bash script for `source <(app completion bash)`. It completes a
command's flags after `-`, a choice flag's choices, file names after another value flag, and
otherwise the command's subcommands, or file names when it has none. Bash expands the word list
of `compgen -W`, so `$(...)` in a choice would run when the flag is completed: a choice that is
empty or has a byte other than a letter, a digit or `_-.:+=@%/,` fails when the script is made.
Other shells are not offered.

## Colour

`cli.color(asked, source, terminal)` decides whether to colour a stream. `Always` and `Never`
from `--color` decide alone. With `Auto`, a non-empty `NO_COLOR` turns colour off, then a
non-empty `CLICOLOR_FORCE` other than `0` turns it on, then `CLICOLOR=0` turns it off, then
`TERM` unset or `dumb` turns it off, and otherwise `terminal` decides. An empty or denied
variable counts as unset, except that a denied `TERM` is not consulted. A program grants
`Env=NO_COLOR,CLICOLOR,CLICOLOR_FORCE,TERM` (`cli.COLOR_VARIABLES`) to have them read; without
an `Env` each counts as denied. `term.paint(text, style, on)` writes one SGR sequence (bold 1,
dim 2, underline 4, colours 30 to 37 and 90 to 97), the text and `ESC[0m`.

## Sanitize

`term.sanitize(text)` makes every control a terminal acts on visible: U+0000 to U+001F except tab
and newline, and U+0080 to U+009F, in caret notation (`\r` is `^M`; ESC and the C1 CSI U+009B
are both `^[`), U+007F as `^?`, and the bidirectional controls U+202A to U+202E and U+2066 to
U+2069 as `<U+202E>`. Write file names, response bodies and child output through it.

## Markdown

`cli.plain(text)` writes Markdown help text, such as a long command description, as plain
terminal text. It parses CommonMark with `hirsel.ai/markdown@1` and keeps each
block's text without its markup: emphasis, code
and link text keep their words, a link drops its destination, a soft break is a space, a hard
break a newline and blocks are one blank line apart. Raw HTML is dropped. Text over 64 KiB, a
million parse steps or nesting 32 deep is refused with the parser's `ParseLimit`. Pass the result
through `term.sanitize` before writing it.

## Width

`term.width(text)` counts columns: an escape sequence (CSI, OSC or a two-scalar escape) counts 0,
a control or a scalar of category Mn, Me or Cf counts 0, a scalar whose East_Asian_Width is W
or F counts 2 and any other counts 1, Ambiguous included. There is no grapheme segmentation. The
width table lives in `hirsel.ai/term@1` and uses the same Unicode version as `std@1`.

## Tables

`cli.table(out, head, rows, pipe_header, color_on)` writes the whole table in one call.
Build rows with `cli.table_cell(text)`, or construct a `TableCell` to request a style
or keep a field at full width. Pass an empty list for no header.

On a terminal, the table reads `stdout.size(out)` once and uses 80 columns if it gives
no size. It reserves two spaces between columns and room for fixed fields. Short
columns take their natural width, the other columns share the space, and spare
columns go to truncated fields from left to right. Truncation uses display width
and adds `...` when the field has at least five columns. Styling follows padding
and truncation.

On a pipe, each row ends in LF and columns are separated by one tab. A header is
written when `pipe_header` is true. Fields escape tab, LF and backslash as `\t`,
`\n` and `\\`. The terminal form also spells field tabs and newlines visibly so
they stay within a row. Both forms run `term.sanitize` on each field.

## Diagnostics and writes

`cli.error(err, text, status, color_on)` writes to stderr and returns the chosen
`Error(Exit(status))`. `cli.warning` and `cli.hint` write to stderr and return any
write error to the caller. All three sanitize the text and can style their prefix.
`cli.check_path(filename)` checks the spelling of names relative to a granted `Dir`
and gives a diagnostic for absolute paths, parent traversal and other invalid
components. The directory capability checks access when it opens a path.

`cli.write_out(out, text)` and `cli.table` return the stdout `WriteError`, including
the number of bytes written. A writer loop propagates `Closed` to `main`, where it
can exit successfully when the consumer has gone away. For example, `main` can
match `Error(e)`, handle `Closed` in `e.error`, and return `Ok(())`. Other
write errors can still become a nonzero status.

## Prompts

Create `cli.prompt_input(i, max_bytes)` from `Stdin` and pass it by `mut` to each
prompt. It retains any bytes buffered for later lines.
`cli.prompt_line(mut reader, err, text, no_input)` writes a sanitized prompt to
stderr and reads one UTF-8 line, stripping LF or CRLF. It returns `None` at EOF
and `PromptUnavailable` if stdin is a pipe or `--no-input` is set.
`cli.prompt_secret(i, err, text, uses, no_input)` writes the prompt the same way, then
reads one line with echo off through `stdin.read_secret` and returns it as a `Secret`
with policy `uses`. The program never holds the typed bytes. It returns `None` at EOF,
`PromptUnavailable` as `prompt_line` does, and `PromptSecret(e)` for the read's other
errors, such as `Empty`, `TooLong`, `Busy` or `Policy`. The terminal discards
typed-ahead input when echo goes off, so a line buffered in a reader is not the secret.
`cli.confirm(mut reader, err, question, assume_yes, no_input)` accepts `y` or
`yes` after ASCII trimming and case folding. `--yes` accepts immediately.
Otherwise, EOF, a different answer or unavailable input declines.

## Config

`cli.config` reads flat startup settings from long flags and an optional `Env` grant in one
pass, with no spec to declare. Each getter names a key, and the key fixes its flag and its
variable. Use `cli.spec` and `cli.parse` instead when the program has subcommands, short
flags or help text. Call `finish` before using the values. A failed read records the key and
its problem, so the remaining getters run in the same pass.

```hirsel
fn load(e: Env, a: Args) -> Result[(u16, bool, List[String]), String] {
    let mut r = cli.config.new(Some(e), a, 4)
    let port = cli.config.port_or(mut r, "APP_PORT", 8080)
    let verbose = cli.config.bool_or(mut r, "APP_VERBOSE", false)
    let inputs = cli.config.positionals(mut r, 1, 16)
    match cli.config.finish(take r) {
        Ok(()) => Ok((port, verbose, take inputs)),
        Error(errors) => {
            let mut text = string.new()
            cli.config.push_errors(mut text, errors)
            Error(take text)
        },
    }
}
```

Run as `app --app-port 9000 --app-verbose in.csv` with `--grant 'Env=APP_PORT,APP_VERBOSE'`.

Pass the number of getter calls to `new` to keep details for every read that fails. With a
smaller bound, the reader keeps the first errors and `finish` puts one `More(n)` after them
for the rest. `finish` returns `Ok(())` exactly when no read failed, including when the bound
is zero.

| Getter | Accepted value | Placeholder on error |
|---|---|---|
| `string` | UTF-8, including an empty value | Empty string |
| `u64` | Unsigned 64-bit decimal integer | `0` |
| `i64` | Signed 64-bit decimal integer, with an optional leading minus | `0` |
| `bool` | Exactly `true` or `false` | `false` |
| `port` | Decimal integer from 0 through 65535, returned as `u16` | `0` |
| `duration_ms` | Unsigned 64-bit decimal millisecond count | `0` |
| `log_level` | Exactly `debug`, `info`, `warn` or `error`, as a `telemetry.Level` | `Info` |

Numeric input is parsed as written: whitespace, a leading plus, prefixes, separators and
unit suffixes are invalid. Each `_or` getter returns its fallback only for an authorized but
absent key. Denied, non-UTF-8 and invalid reads record an error and return the placeholder.
`strings(r, key)` returns every value of a repeatable flag in command-line order or, when the
flag is absent, the variable's value as one element. It never splits a value.

**Names.** The flag is `--` followed by the key with ASCII letters lowercased and each `_`
written `-`: key `APP_PORT` is flag `--app-port`. A key is one or more ASCII letters, digits
or underscores; any other key gives `KeyError(key, Invalid("a key is ASCII letters, digits
and _"))`.

**Tokens.** `new` splits the arguments once. `--` ends the flags. `--name=value` attaches a
value, which may be empty or start with `-`. `-` is a positional. Any other token starting
with `-`, including `-v` and `-5`, is an unknown flag. Anything else is loose: a positional,
or the value of the flag just before it. `bool` getters read a switch, which never takes the
next token; `--name=true` and `--name=false` also work. Every other getter reads a valued
flag, whose value is attached or is the loose token after it. A repeated scalar flag is
`Repeated`. Reading one key as a switch and as valued is `Invalid("read as a switch and as a
value")`. `positionals(r, min, max)`, called after the flag getters, claims the loose tokens
no flag took. `finish` reports every unclaimed flag as `Unknown(token)`, with the text before
any `=`, and every unclaimed loose token as `Unexpected(token)`.

| Arguments | Getters | Result |
|---|---|---|
| `--b pos --x 1` | `bool(B)`, `u64(X)` | `B = true`, `X = 1`, positional `pos` |
| `--b pos --x 1` | `string(B)`, `u64(X)` | `B = "pos"`, `X = 1`, no positionals |
| `--n -5` | `i64(N)` | `KeyError(N, NoValue)`, `Unknown("-5")` |
| `--n=-5` | `i64(N)` | `N = -5` |
| `a -- --x` | `positionals(0, 2)`, `u64_or(X, 7)` | `X = 7`, positionals `a`, `--x` |
| `--x 1 --x 2` | `u64(X)` | `KeyError(X, Repeated)` |
| `--tag a --tag=b` | `strings(TAG)` | `["a", "b"]` |

**Precedence.** The flag wins over the variable and the variable wins over the fallback. A
flag on the line means the variable is not read, so a denied or non-UTF-8 variable is no
error then. With `source` `None`, every variable reads as absent, never denied.

**Help.** A bare `--help` before `--` that no getter claims makes `finish` return
`Error([Help(text)])` and nothing else. `text` has one line per key in call order: the flag,
` <value>` for a valued getter, two spaces and the key, then ` (default: VALUE)` for an `_or`
getter or ` (repeatable)` for `strings`, and finally `ARGS: min..max arguments` when
`positionals` ran. The lines are built only when `--help` is present.

**Reporting.** `push_errors(mut out, errors)` writes one line per error in getter order:
`KEY: missing`, `read denied`, `not UTF-8`, the expected format, `no value` or `repeated
flag`; `TOKEN: unknown flag`; `TOKEN: unexpected argument`; the usage for `Help`; and
`and N more`. An error names the key or the token typed, never a flag's value or a
variable's value. Keep credentials in `Secret` grants rather than `Env`.

**Cost.** `new` copies the arguments into the reader. Each getter compares its flag against
every flag token, so g getters over A argument bytes take O(g × A) steps.

## JSON output

`cli.envelope.ok(result)` returns `{"ok":true,"result":RESULT}`, copying `result` verbatim
after checking it is one complete JSON value, or the `std.json.Error` when it is not.
`cli.envelope.failed(cli.envelope.Failure(code:, message:, hint:))` returns
`{"ok":false,"error":{"code":CODE,"message":MESSAGE,"hint":HINT}}` with each text escaped and
`"hint":null` for `None`. Both shapes always carry every key. Write one envelope per run to
stdout with `cli.write_out`, and keep human diagnostics on stderr.

## Progress

`cli.progress.start(err, label)` writes an initial frame to a terminal or a
single `label...` line to a pipe. The caller passes the returned state to
`cli.progress.update(mut p, err, clock)` from its work loop and calls
`cli.progress.stop(take p, err)` to clear the terminal line. Use the same
stderr throughout.

The first terminal update reads the clock to start the interval. Subsequent
updates redraw at most once per 100 ms. A pipe needs only the start line.
Progress sanitizes the label, reads the clock only for a terminal, and keeps
the cursor visible. It uses stderr and the passed clock, with no task grant.

## Departures from clap

- A negatable switch shows as `--[no-]color` in help, as git does, instead of clap's two rows.
- There is no `help` subcommand; `-h` and `--help` show the same page, since there is no long
  help.
- `[env: NAME]` does not show the variable's value.
- A row with no help ends at its name, with no padding after it.
- The usage in an error is the command's usage, not one built from the arguments given.
- Help wins over problems found before it on the line.
- A root with positionals and subcommands has one usage line.
- Several problems are reported in one message, one `error:` line each, up to `max_errors`.
