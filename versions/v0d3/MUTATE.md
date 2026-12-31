<!--
Copyright 2026 Matt Harrison
SPDX-License-Identifier: Apache-2.0
-->

# Spore OS Protocol — Mutate

A mutator changes request arguments before delivery. Its manifest lists fully
qualified request capabilities under `mutates`. There is at most one mutator
per capability. The hub authorizes the request first, applies the mutation,
then runs any [guards](GUARD.md) against the result.
If installed nodes declare the same capability, the hub blocks requests to
it until the conflict is removed.

## Example: Normalize a temperature input

```text
Caller -> Hub:       com.example.thermostat.set temperature=68 unit=F ~h1
Hub -> Mutator:      mutate apply com.example.thermostat.set temperature=68 unit=F cast=com.example.panel ~m1
Mutator -> Hub:      ~m1:com.example.thermostat.set ok temperature=20 unit=C
Hub -> Thermostat:   com.example.thermostat.set temperature=20 unit=C cast=com.example.panel ~h1
Thermostat -> Hub:   ~h1:com.example.thermostat.set ok
Hub -> Caller:       ~h1:com.example.thermostat.set ok capture=com.example.thermostat
```

The mutator replies on the fresh mutation handle with only the arguments to
add or replace. Omitted arguments, flags, and routing information do not
change. Witness links this round trip to the caller's handle. If the mutator
cannot return a valid patch, the hub does not deliver the request.
