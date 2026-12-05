<!--
Copyright 2026 Matt Harrison
SPDX-License-Identifier: Apache-2.0
-->

# Spore OS Protocol — Wire Grammar
**Version:** v0d3

The wire uses newline-delimited plaintext. See [ERRORS.md](ERRORS.md) for errors.

## Request

```text
capability [key=value ...] [flag ...] ~handle
```

The hub adds `cast=` and routes the request to the node exposing the capability.
For a [raw-role](ROLES.md#raw) address, the hub extracts `~handle` and optional
`cwd=` tokens from anywhere after the address. It wraps the remaining text as
`raw=` without parsing other fields or pipes.

## Response

```text
~handle:capability [key=value ...] ok capture=node_id
```

Every request gets one response, with exactly one of `ok` or `error`.
The responding node or the hub supplies that flag; the hub adds `capture=`.
Commands with no outputs still receive `ok`.
A successful cancellation has both `ok` and `cancelled`.

## Broadcast

```text
publish topic [key=value ...] [flag ...]
```

Broadcasts have no handle or response. The hub adds `cast=` and sends the
message to current subscribers. Only the node declaring a topic may publish to
it. Delivery is fire-and-forget: there is no waiting, retrying, or buffering.
Subscriptions do not persist across disconnects; nodes must subscribe again.
Broadcasts also appear in the [witness stream](ROLES.md#witness).

## Parts

### Capability

A capability is a single token; dots are a
naming convention. Capabilities are declared in node manifests.

A trailing `?` on a capability token requests a [hint](ROLES.md#hint)
instead of invoking the capability, for example `clock.get_time?`.

### Prefixes

`publish` starts a broadcast; `witness` starts a witness message. See
[ROLES.md](ROLES.md#witness) and [RESERVED.md](RESERVED.md#grammar).

### Handle

The caller supplies `~handle` to match a request with its response. Handles are
global: reusing one while a request is in flight returns `HandleInUse`. The
response echoes it as `~handle:capability`. The token after `~` is arbitrary;
it has no built-in meaning.

### Arguments and Flags

Arguments use `key=value`; flags are bare tokens. A flag is true when present
and false when absent. Booleans instead use an explicit `true` or `false`.

| Value | Example |
|---|---|
| String | `name="hello world"` |
| Boolean | `enabled=true` |
| Array | `items=[a, b, c]` |
| Object | `point={x: 1, y: 2}` |
| String with line breaks | `content="first line\nsecond line\n"` |

Single-quoted strings are literal. Double-quoted strings recognize `\\`, `\"`,
`\n`, `\r`, and `\t`; other backslash sequences remain unchanged.

Use `\n` and `\r` in double-quoted strings to encode line breaks inside a
value. These escapes preserve the value without adding physical lines to
the wire message. `<<` and `>>` inside quoted values are literal text.

The hub injects `cast=` on forwarded requests and broadcasts. For direct calls
it identifies the caller; for delegated calls it is `actor:origin`. The actor
receives the response, while ordinary authorization uses the origin. Nodes
cannot supply `cast=` themselves.

## Streamed responses

The opening line identifies the request by handle and capability. It can
carry ordinary response fields and flags and declares at least one streamed
string field with `key=<<`. It does not carry completion status. Each field
is declared once; streamed field names cannot contain `:`, `<`, or `>`.

```text
~h1:command flag arg=okay value=<< value2=<<
~h1:value<< Here is where it starts.\n
~h1:value2<< Meanwhile, "value2" can arrive first.\n
~h1:value<<   And here is the rest.
~h1:value>>
~h1:value2>>
~h1:command ok capture=example.node
```

Start a chunk with `//` to exclude it from the output.

## Piping

A pipe sequences calls from left to right:

```text
dialog.file_picker ~h1 | SPORE.node.install
```

Only the first stage has the caller's handle. The hub uses internal handles for
intermediate stages and returns the final response under the original handle.
Each node receives a normal call with resolved arguments.

The hub forwards response fields and non-protocol flags that match the next
stage's inputs; unmatched fields and protocol fields are not forwarded. Stages
can also have explicit arguments and a `timeout=` override.
If a stage returns `ok cancelled`, the hub stops the pipe and returns that
response under the original caller's handle. Later stages are not executed.

Intermediate stages use `cast=SPORE.pipe:<original_caller>`; the final stage
uses `cast=<original_caller>`. Ordinary authorization uses the original caller;
protected operations check the actor. See [ERRORS.md](ERRORS.md#pipes) for
failures.
