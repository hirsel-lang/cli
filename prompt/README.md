# hirsel.ai/prompt

Terminal prompts for Hirsel command-line programs: one line, a secret with echo off, or a
yes/no confirmation, read from `Stdin` with the prompt written to stderr. The package lives
in the `prompt` directory of the cli repository and uses `std@1` and `hirsel.ai/term@1`.
Its functions reach `Stdin` and `Stderr`, so only a program that prompts grants `Stdin`.
Depend on it with a Git locator whose `dir` is `"prompt"`.

## Prompts

Create `prompt.prompt_input(i, max_bytes)` from `Stdin` and pass it by `mut` to each
prompt. It retains any bytes buffered for later lines.
`prompt.prompt_line(mut reader, err, text, no_input)` writes a sanitized prompt to
stderr and reads one UTF-8 line, stripping LF or CRLF. It returns `None` at EOF
and `PromptUnavailable` if stdin is a pipe or `--no-input` is set.
`prompt.prompt_secret(i, err, text, uses, no_input)` writes the prompt the same way, then
reads one line with echo off through `stdin.read_secret` and returns it as a `Secret`
with policy `uses`. The program never holds the typed bytes. It returns `None` at EOF,
`PromptUnavailable` as `prompt_line` does, and `PromptSecret(e)` for the read's other
errors, such as `Empty`, `TooLong`, `Busy` or `Policy`. The terminal discards
typed-ahead input when echo goes off, so a line buffered in a reader is not the secret.
`prompt.confirm(mut reader, err, question, assume_yes, no_input)` accepts `y` or
`yes` after ASCII trimming and case folding. `--yes` accepts immediately.
Otherwise, EOF, a different answer or unavailable input declines.

## Status

`hirsel check` refuses this package for now: its terminal check and secret read are outside
the Direct subset until the compiler supports them. Core cli does not depend on it.
