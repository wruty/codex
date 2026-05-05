# Configuration

For basic configuration instructions, see [this documentation](https://developers.openai.com/codex/config-basic).

For advanced configuration instructions, see [this documentation](https://developers.openai.com/codex/config-advanced).

For a full configuration reference, see [this documentation](https://developers.openai.com/codex/config-reference).

## TUI status line

The `[tui].status_line` setting accepts an ordered list of item identifiers for
the footer status line. Existing identifiers continue to work, including
`model`, `model-with-reasoning`, `current-dir`, `project-name`, `git-branch`,
`run-state`, `context-remaining`, `context-used`, `context-window-size`,
`used-tokens`, `total-input-tokens`, `total-output-tokens`, `five-hour-limit`,
`weekly-limit`, `codex-version`, `session-id`, `fast-mode`, `thread-title`, and
`task-progress`.

Usage bar identifiers:

- `context-usage-bar`: context usage progress bar.
- `context-usage-percent`: context usage percentage.
- `context-used-tokens`: used context token count.
- `context-window-tokens`: model context window token count.
- `token-usage-bar`: token usage progress bar, shown when a token limit is available.
- `token-usage-percent`: token usage percentage, shown when a token limit is available.
- `token-used`: used token count.
- `token-limit`: token usage limit, currently the active thread goal token budget when present.
- `usage-bars`: compact combined context/token usage summary.

Example:

```toml
[tui]
status_line = ["model-with-reasoning", "current-dir", "usage-bars"]
```

For checking the individual progress bars:

```toml
[tui]
status_line = ["context-usage-bar", "token-usage-bar", "usage-bars"]
```

On wide terminals, `usage-bars` renders like
`Ctx  62% 160,000/258,400 | Tok  41% 8,200/20,000`. On narrow terminals, it
uses compact counts such as `Ctx 62% 160k/258k | Tok 41% 8.2k/20k`.
