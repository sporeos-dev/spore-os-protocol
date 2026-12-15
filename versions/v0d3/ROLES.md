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

Address the node by ID or unique abbreviation. The required `~handle` and
optional `cwd=` can appear in either order, anywhere after the address. They
must be whitespace-separated tokens outside quotes, arrays, and objects.
If repeated, the hub uses the first handle and the last `cwd=` value and
removes all of those tokens. The hub wraps the remaining text as `raw=`
without interpreting other fields or pipes and routes it as a normal request.

```text
git status ~h1
→ dev.sporeos.foundry.git raw="status" ~h1 cast=caller

git ~h2 status cwd="/Work/my repo" --short
→ dev.sporeos.foundry.git raw="status --short" cwd="/Work/my repo" ~h2 cast=caller
```

## Hint

A leading `?` requests a hint about the text that follows without executing it.

The hub gathers its own hints and can send the context as `body=` to
`<node-id>.hint` on a matching `hint` node. It returns one combined reply
as `~handle:?`. Matching and result fields are unspecified.

```text
Caller -> Hub: ? example.guide sta ~h1 cwd="/work"
Hub -> Node:   example.guide.hint body="example.guide sta" cwd="/work" ~h2 cast=SPORE.hub:caller
Hub -> Caller: ~h1:? suggestions=["example.guide status"] ok capture=SPORE.hub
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

