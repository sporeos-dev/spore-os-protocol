<!--
Copyright 2026 Matt Harrison
SPDX-License-Identifier: Apache-2.0
-->

# Spore OS Protocol — Guard

A guard allows or denies delivery on a route. It adds checks to
[permissions](SECURITY.md#permissions-api) for Spore traffic, not direct
OS access. A guard manifest lists fully qualified request capabilities under
`guards`. After ordinary authorization, every guard on the route must allow
the request before it is delivered.

## Example: Deny a file read

```text
Caller -> Hub:   filesystem.read path="/outside/report.txt" ~h1
Hub -> Guard:    guard check com.example.filesystem.read path="/outside/report.txt" cast="caller" ~g1
Guard -> Hub:    ~g1:com.example.filesystem.read ok allowed=false
Hub -> Caller:   ~h1:filesystem.read error code=NotPermitted.Policy what="path outside allowed directory" capture=SPORE.hub
```

The guard replies on the fresh check handle; Witness links it to the caller's
handle. A guard must be connected to answer. If unavailable, the hub denies
the request until the guard reconnects or is uninstalled.
