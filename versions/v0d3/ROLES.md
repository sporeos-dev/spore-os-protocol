<!--
Copyright 2026 Matt Harrison
SPDX-License-Identifier: Apache-2.0
-->

# Spore OS Protocol — Roles

Nodes declare roles in their manifest.

## I/O

The `io` role identifies an interface for interactive exchanges, such as
confirmations. These interactions are distinct from streamed response fields.

## Stream

Live output streams, including [working output](GRAMMAR.md#streamed-responses)
that is not included in the final response. This does not replace the final
response of a request.

## Raw

Address the node by ID or unique abbreviation. The hub wraps the text before
the trailing handle as `raw=` and routes it as a normal request.

```text
git status ~h1
→ dev.sporeos.foundry.git raw="status" ~h1 cast=caller
```

## Hint

A trailing `?` asks for help, not execution. The hub can answer from the
manifest and ask the owning node for more detail.

```text
capability?
```

## Test

End-to-end tests describe messages to send and replies or events to
expect. The manifest format is open.

## Health

The hub gathers pass/fail self-checks from participating nodes and
distinguishes failure from no reply. Probe syntax is open.

## Witness

Witnesses get fire-and-forget copies of all messages and events without
subscribing. They handle their own filtering and storage.

Copies start with `witness ` and include `spore.time=` and a
[witness flag](RESERVED.md#flags).

```text
witness Something happened
```

