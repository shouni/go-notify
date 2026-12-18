# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Go Notify is a **library, not a CLI** — it has no `main` and no `cmd/`; nothing here should grow a command-line surface. Its place in the library family is described in the public-docs library list (`public-docs/docs/libraries.md`, "go-notify").

The `notify` package exists to absorb what consuming services would otherwise each hand-roll in their own Slack adapter. **Do not list the consumers here** — such a list goes stale and some of them are private; find them with:

    grep -l "shouni/go-notify" ~/GolandProjects/*/go.mod

## Commands

```bash
go build ./...
go vet ./...
gofmt -l .                        # must print nothing; `gofmt -w .` to fix
go test -race ./...               # full suite
go test -race ./slack/... -run TestName   # single test
golangci-lint run                 # config in .golangci.yml
govulncheck ./...
```

CI (`.github/workflows/ci.yml`) only calls the shared reusable workflow `shouni/workflows/.github/workflows/go-ci.yml@v1` on push/PR to `main`/`develop`; the jobs (build, vet, gofmt, `go test -shuffle=on -race`, golangci-lint at the version pinned there, govulncheck) are defined in that repo. This repo passes only the fuzz inputs: `FuzzFormatMarkdown` and `FuzzSplitSectionText` for 60s each on every run. Branches: work on `develop`, `main` is the release branch, tags drive pkg.go.dev.

## Architecture

```
notify/       # the channel-agnostic abstraction
  notify.go     # Notifier / Message / Level / Disabled
  body.go       # Body — notification body builder
  pipeline.go   # Pipeline — success / failure / skipped triple, WithTitles for per-call headings
slack/        # Slack Incoming Webhook implementation
docs/slack.md # Slack-specific reference; the README stays channel-agnostic
```

Both packages live in subdirectories; nothing sits at the module root, matching the rest of the library family (`go-http-kit/httpkit`, `go-remote-io/remoteio`, `go-utils/*`). The import path therefore repeats the name (`github.com/shouni/go-notify/notify`).

`slack` imports `notify`; never the reverse. A new channel is a new subpackage implementing `notify.Notifier` — `notify` itself must not need editing to accommodate one.

### The channel-agnostic boundary

**`notify.Body` emits standard Markdown** (`**bold**`, `[text](url)`), *not* Slack mrkdwn. Converting to a channel's dialect is the channel package's job (`slack/blocks.go` `formatMarkdown`). This is the single most important invariant here: the moment `Body` emits `*bold*` or `<url|text>`, adding Discord means either rewriting every call site or parsing mrkdwn back out. `TestNotifyRendersBodyAsMrkdwn` in `slack/notifier_test.go` pins the seam.

`Body` methods skip empty values, which is what removes the per-field `if value != ""` blocks from callers. `String()` on a Body that was never written to returns `NotAvailable` (`"N/A"`) rather than an empty string — an empty notification is never the intent, and Slack's section block rejects empty text.

`notify.CodeSpan` is the deliberate escape hatch from that seam. `Code` only builds "label + one value", so a caller wanting a unit, an emoji, or two monospaced values on one line would otherwise write backticks inline — the invariant above leaking into consumers. `CodeSpan` gives them the markup without letting them author it. If a new case can't be expressed with `CodeSpan` + `Field`, add a `Body` method rather than letting a call site write Markdown.

`Body.URIField` (with `gcsConsoleURL`) is the helper consumers would otherwise copy: a `gs://` URI renders as a link to Cloud Console with the `gs://` string as display text — the URI stays copy-pasteable into `gcloud storage`, and `gs://` is a dead string in every channel anyway — while any other value falls through to `Field`. GCS-awareness in a channel-agnostic package is deliberate: the boundary here is about output *markup* (Markdown vs mrkdwn), not content sources, and the consuming services store artifacts in GCS only.

`notify.JoinURL` absorbs a different flavour of the same duplication: consumers' private detail-page URL builders all shaped "if the base URL or the ID is empty return `""`, join, and return `""` if the join fails". They converge on that shape because `Body.Link` skips a row whose URL is empty, and that contract belongs to this package; the URL assembly that satisfies it therefore belongs here too. It returns a string rather than `(string, error)` for the same reason: an error would just be turned back into `""` by every caller.

`Body.Heading` and `Body.Bullet` exist for the same reason. `slack/blocks.go` converts `## ` and `- ` (`headerRegex`, `listItemRegex`); without a `Body` method for each, a caller wanting a sub-heading or a variable-length list hand-writes the markup through `Text` — the same leak `CodeSpan` plugs. `TestNotifyRendersHeadingAndBulletAsMrkdwn` pins the pair to the conversion.

`Body.Block` emits its fences on their own lines. `` ```content``` `` on one line is not a fenced block in CommonMark — the first content line is eaten as the info string and the closing fence never matches — and `slack/blocks.go` relies on the line-anchored form to find blocks to protect.

### Disabled, not error

`slack.NewNotifier` returns `notify.Disabled()` when the webhook URL is blank or whitespace, and only errors when a URL *is* configured but the HTTP client is nil: a blank webhook means "notifications off", not a startup error, for every consumer alike. `notify.NewPipeline` likewise replaces a nil notifier with `Disabled()`.

`notify.Enabled(n)` reports whether a notifier actually sends, so callers can skip expensive body construction. `Pipeline.Enabled()` forwards it.

`Pipeline.Failure` and `Pipeline.Skipped` append their trailing section to a *copy* of the caller's `Body` (`pipeline.go: derive`, `body.go: clone`): the API takes a `Body` per outcome, so reuse is the shape it invites, and appending in place puts the previous failure's 「エラー内容」 (error) section into the next notification. `clone` copies the raw builder, not `String()`: `String()` trims the trailing newline, and `separate()` reads that newline to decide whether to insert a blank line, so a round-trip through `String()` silently loses the blank line before the appended section. `TestPipelineBodyReuseAcrossOutcomes` pins all three outcomes.

`Pipeline.WithTitles` returns a copy with different headings, so a caller needing a per-command title stays on `Pipeline` instead of re-implementing the `Enabled` check and the failure's error section against the bare `Notifier`. Titles are replaced, not merged: each call site fills in only the outcome it is about to send.

### Level

`Message.Level` carries the outcome in a form a channel can act on, which a heading string cannot (the workaround it replaces is `✅` / `❌` / `⏭️` inside the title text).

`Pipeline` sets it; callers never pass it. Letting a caller supply both a heading and a level only creates room for the two to disagree. `LevelNone` is the zero value, so a `Message` built by hand keeps its current behaviour, and `slack` renders it exactly as before.

Both places that enumerate `Level` are exhaustive on purpose and the `exhaustive` linter (`check: [switch, map]`) holds them that way. `Level.String()` lists `LevelNone` explicitly instead of folding it into `default`, and `slack.levelColors` carries `LevelNone: ""` instead of omitting the key. The map is the reason the linter is configured for maps at all: a missing key returns the zero value, so a new level added without a colour would post silently uncoloured rather than fail to compile. Adding a level fails lint in both packages until it is handled.

Rendering is the channel's call. `slack` maps the three levels to `good` / `danger` / `warning` and wraps the blocks in a coloured attachment; `LevelNone` stays as top-level blocks, because an attachment indents the body and there is no reason to change how existing, level-less notifications look.

The two branches set the fallback text differently, and this is not cosmetic. With top-level `blocks`, Slack treats `WebhookMessage.Text` as fallback only and does not render it. Move the blocks into an attachment and `Text` becomes actual message body, so leaving the title there prints it twice — once as text, once in the attachment's header block. The coloured branch therefore leaves `Text` empty and puts the title in `Attachment.Fallback`, which keeps push-notification wording intact. `TestNotifyLevelDoesNotDuplicateTitle` pins it.

`NewNotifier` is the only export of `slack`; keep it that way rather than adding a concrete client type or send helpers as a second way in.

### Slack escaping rules

`formatMarkdown` and `escapeMrkdwn` are both one call to `replaceSegments`, which walks a regex's matches and applies one transform inside the matched spans and another outside. The two differ only in the regex and the pair of transforms; keep the traversal in one place.

`formatMarkdown` converts links **before** escaping, and this order is load-bearing. Slack requires `&`, `<`, `>` to be HTML-escaped **in plain message text only** — inside `<URL|text>` constructs and mentions they are already parsed as syntax. Escaping a GCS signed URL's `&` separators would rewrite the signature and produce a 403, so `preservedRegex` deliberately skips scheme-prefixed links (`<https://…>`, `<mailto:…>`) and mentions (`<@U…>`, `<#C…>`, `<!here>`).

`preservedRegex` matches only *those* constructs, not any `<…>`, because an error string containing `<nil>` must be escaped rather than mistaken for a link. That distinction is what `TestFormatMarkdownEscapesSpecialCharacters` and `TestFormatMarkdownSignedURLIsNotEscaped` guard from opposite sides — changing one without the other will break the other's case.

Blockquote (`>` at line start) is consequently unsupported; it is indistinguishable from a character needing escape.

Fenced code blocks are exempt from markup conversion but not from escaping. `formatMarkdown` splits on `fencedBlockRegex` and runs `convertMarkdown` only outside the fences; inside, it applies `mrkdwnEscaper` directly rather than `escapeMrkdwn`, because a block exists to show text verbatim — a string that happens to look like `<https://…>` is a string there, not a link. Without the split, `Body.Block` mangles exactly what it is for: a pasted stack trace's `- ` becomes `• ` and `**` becomes `*`. `TestFormatMarkdownPreservesCodeBlockContent` and `TestFormatMarkdownConvertsAroundCodeBlock` pin the two sides. An unterminated fence deliberately does *not* match, so one broken fence can't silently exempt the rest of the message.

`linkRegex` allows one level of balanced parentheses in the URL. Ending the URL at the first `)` would cut `https://example.com/a_(b)_c` mid-path and splice the remainder after the display text (`<https://example.com/a_(b|text>_c)`) — worse than not converting at all. A URL whose parens don't balance still doesn't match, and that is the intended fallback: literal Markdown is readable, a mangled link is not.

`listItemRegex` uses `[ \t]` rather than `\s` for the same reason `preservedRegex` is narrow: `\s` swallows the preceding newline, so a list item at the start of a segment (`formatMarkdown` converts per segment) would consume the line break separating it from the previous line.

### HTTP

No package here owns HTTP concerns. All outbound traffic goes through `go-http-kit`'s `httpkit.Poster`, injected into constructors — it carries timeouts, exponential-backoff retry (go-http-kit's own `retry` package), SSRF-safe dialing, and response-size limits. Take the narrow `httpkit.Poster` interface, not `*httpkit.Client`, so tests can substitute a fake. Package code contains no retry loops, no `http.Client`, no status-code handling.

That includes the retry policy: **webhook posts are not idempotent**, yet `httpkit.New()` retries by default. The user-facing explanation and the `WithoutRetry()` fix are in `docs/slack.md` ("Retries") and the `NewNotifier` doc comment. The choice stays with the caller because whether a duplicate notification is worse than a dropped one is an application decision. Do not paper over it by constructing a client inside this package — that would silently discard the injected one and take the choice away.

A tool whose callers supply raw mrkdwn or Block Kit should not use this library: it reformats and escapes everything it is given.

### Slack package internals

- `notifier.go` — the unexported `notifier` holds the requester and the webhook URL, nothing else. `NewNotifier` holds the disabled-vs-error policy above; `Notify` implements `notify.Notifier`. An empty `Message.Title` is an error, not a cue to guess: deriving a heading from the body's first line was a feature nothing used, and `Pipeline.send` rejects an empty title too. A send failure comes back as the unexported `sendError`, whose `Error()` replaces the webhook URL with `<webhook URL>` and whose `Unwrap()` returns the cause untouched. The URL *is* the credential for an Incoming Webhook, and both `net/http` (`*url.Error`) and httpkit (`HTTP request failed (URL: …)`) put the destination into the error text, which every service then hands to `slog.Error` as-is — so the redaction has to happen here, on the only path that knows the URL. Don't turn this into a `fmt.Errorf` again. `TestNotifyRedactsWebhookURLInSendError` pins it.
- `payload.go` — the wire shape of the Incoming Webhook payload (`webhookMessage`, `attachment`, `block`, `textObject`) and the four block constructors, written by hand. A webhook needs no API client, Socket Mode or events, so **don't import `slack-go/slack` for a convenience type**: it would put `slack-go` plus `gorilla/websocket` into the module graph (and the Dependabot and govulncheck queues) of every service that notifies. `TestPayloadWireShape` pins the exact JSON for all four levels; the black-box tests decode the payload through JSON (`sentMessage`) rather than through internal types, so a type change cannot pass while the wire form drifts.
- `blocks.go` — Markdown→mrkdwn conversion, escaping, Block Kit assembly, and the size handling for both blocks: the body is **split** into section blocks of at most `maxSectionLength` (2900, under Slack's 3000 limit) at line boundaries (`splitSectionText`), and the heading is truncated at `maxHeaderLength` (150, which *is* Slack's limit). The heading limit is not cosmetic — exceeding it returns `invalid_blocks` and loses the whole notification. `TestNotifyTruncatesLongTitle` pins it.

Truncation measures in runes (`utf8.RuneCountInString`) but cuts in grapheme clusters (`truncate.go: truncateGraphemes`), never in bytes. The cut has to be cluster-based or a combining mark or ZWJ emoji gets split; the guard can stay rune-based because cluster count never exceeds rune count, so it never misses a message that needs shortening.

`truncateSectionText` closes an unterminated fence afterwards. `Body.Block` is the method that carries long content, so it is the one truncation lands inside, and a fence left open breaks the rest of the rendering.

**Both halves are fuzzed** (`FuzzFormatMarkdown`, `FuzzSplitSectionText`), because the failure they guard is an oversized section block, which Slack answers with `invalid_blocks`, losing the whole notification. Three rules came out of it:

1. A line with no breakable space must still be split: **Japanese has no spaces between words**, so this is the normal case for Japanese notifications, not an edge case.
2. Splitting inside a fence costs `"```" + "\n"` to reopen *and* `"\n" + "```"` to close, so `maxPieceLength` drops `2*fenceReserve` (comment on the constant).
3. A single link longer than the limit is cut inside `<...>` as a last resort (`splitLongLine`): a broken link is a worse-looking message, an oversized block is no message at all.

Two counting rules follow from that and are easy to regress: the limit is checked in runes (`utf8.RuneCountInString`), so any code choosing a cut position must budget in runes too even while stepping by grapheme cluster (`lastBreaks`) — a cluster can be several runes, and combining marks or invalid UTF-8 then push a chunk one over. And the fuzz target asserts only that splitting does not *introduce* a fence imbalance; fixing input that arrived unbalanced is not the splitter's job.

**The body is split, not truncated, and the split respects links and fences** — a cut inside `<url|text>` breaks the markup, and a GCS signed URL is ~860 characters, so a few of them cross a single block's limit. `splitSectionText` breaks at line boundaries; an overlong line breaks at a space outside `<...>` (`splitLongLine` / `lastBreakableSpace`); crossing a fence closes it at the end of one block and reopens it at the start of the next (`fenceReserve` keeps room for that). Only when the body still exceeds `maxSectionBlocks` (20 — Slack allows 50 per message, header/divider/footer take 3) is the last block truncated with the note, fence closed *before* the note so the note is not swallowed by the code block. `TestSplitSectionTextKeepsLinksIntact` and `TestSplitSectionTextClosesAndReopensFence` pin the two invariants.

Config comes from the environment at the call site, never inside the package. `SLACK_WEBHOOK_URL` is the whole of it.

The payload carries no `username`, `icon_emoji` or `channel`, and there is no option to set them. An Incoming Webhook owned by a Slack app [cannot override](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks) any of the three — they always come from the app's own configuration, and no scope changes that. Options for them would only work on legacy custom-integration webhooks, which Slack has deprecated; documenting a knob that does nothing costs more than not having it. Per-service identity is a Slack-side matter — give each service its own app. Per-message identity would need `chat.postMessage` with `chat:write.customize`, a different API this package does not use.

If a genuinely effective option appears later (a footer toggle, say), adding `opts ...Option` back to `NewNotifier` does not break callers that pass none.

## Conventions

- **English throughout; do not mix Japanese back in.** Comments, doc comments, error/log/panic messages, test assertion messages and subtest names (`t.Run` / table `name`) are English. Doc comments follow pkg.go.dev style (`Name does …`), one per exported *and* unexported symbol. Error strings follow ST1005 (lowercase, no trailing punctuation); wrap with `%w`.
- **Japanese stays only as data**: the Slack-facing labels the owner reads (`errorLabel` 「エラー内容」, `reasonLabel` 「理由」, the footer's 「送信時刻」, the body truncation note) and test fixtures and inputs.
- `README.md` is English and `README.ja.md` is its Japanese version; update the two together. `docs/slack.md` is English.
- Constructors validate up front and return an error only for a configuration that cannot work (`slack.NewNotifier`); `notify.NewPipeline` cannot fail and returns `*Pipeline` alone. There are no options today; if one is needed, use `type Option func(*T)` variadics.
- Tests are black-box (`package notify_test` / `package slack_test`) driving a stub `httpkit.Poster`. Use white-box `_internal_test.go` only for unexported helpers — `slack/blocks_internal_test.go` is the one such file, because the Markdown conversion rules are worth testing directly rather than through a webhook payload.
- Comments explain *why*, not *what*. The escaping-order and preserved-construct comments in `blocks.go` are the model: each states the failure it prevents.
