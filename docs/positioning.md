# Positioning

> **Status:** working draft. Veriqik today is a model lexer and parser only. Everything below
> describes where the product is going, not what exists. Open questions are marked **Open**.

## One line

Zanzibar-style authorization with integrity rules built in, in one purpose-built database.

## Who it is for

- **Buyer:** large enterprises in regulated environments that need to control which tools and
  APIs their agents may call, and which users each agent acts for, at the endpoints.
- **Adopter:** platform engineers. Veriqik is a dependency their tool gateway calls. It is not
  embedded inside the gateway and it is not the gateway.
- **Enterprise edition buyer:** security and compliance teams.

## The question it answers

> Can agent A, acting for user U, call tool T on resource R?

- **Delegation:** an agent acting for a person gets at most the intersection of what the agent
  is allowed and what the person is allowed. Integrity rules in the model reject a grant that
  would exceed either side.
- **Short-lived grants:** expiration is part of the model, not a cleanup job.
- **Audit:** "who could access R, and through which grant, on date D".

See [`examples/model/agent.vqk`](../examples/model/agent.vqk) for a model of this question.

## Why Veriqik, not SpiceDB or OpenFGA

Lead with correctness. Speed is table stakes.

1. **Correct by construction.** The model goes further than Zanzibar: write constraints
   (`with (u in member)`), first-class expiration, typed conditions and relation cardinality
   (`[1..1]`). Bad grants are rejected at write time instead of being found in an audit.
2. **One system instead of two.** Veriqik is itself the database, purpose-built for
   authorization, not a service layered on top of a separate general-purpose database.
3. **Easy to start.** A single node is a complete, production-shaped deployment.
4. **Fast.** Low and predictable latency for checks and for list queries ("which documents can
   this delegation read"). This claim needs a published, reproducible benchmark against SpiceDB
   before it is used in any pitch.

## How it fits

```
              planning, retrieval pre-filter          actual tool call
                       (advisory)                     (authoritative)

  agent ──► relay client (local cache)        agent ──► tool gateway ──► Veriqik ──► tool
                 ▲                                                         │
                 └──────────────── pushed changes ─────────────────────────┘
```

- **Tool gateway (authoritative).** Every real tool call is checked against the Veriqik server.
  This is the answer that counts.
- **Relay client (advisory).** Runs beside the agent. The server pushes changes to each relay,
  and each relay caches only the policies for its own users and agents. Agents use it to plan
  and to pre-filter retrieval results. A relay answer is never the final decision.
- **Strict mode.** In strict regulated environments the relay can be disabled entirely. Then
  Veriqik's own latency, availability and audit are the product.

**Open (relay):**

- Fan-out when one change touches many relays.
- Large slices, such as admins who can reach most of the graph.
- Freshness bounded by revision: how a relay reports how stale its answer may be.

## Business model

Open core: correct answers are free and open source; scale, failover and audit are paid.

| Free and open source | Paid |
| --- | --- |
| Database engine and model language | Distributed version with horizontal scaling |
| Checks and list queries | Relay client |
| Single-node deployment | Audit and point-in-time replay |
| Basic production high availability (**Open**) | Directory sync |
| | Support and SLA |

- Strict regulated customers pay for scaling, failover and audit.
- The relay client sells to teams that care most about speed.

**Open (business):**

- Does the free edition include basic production high availability (a standby or replica),
  so that single-node users can run it in production without paying?
- Which ships first as paid: a self-hosted enterprise license or a managed cloud.

## Open questions (product)

- When a person loses access, what happens to grants already made to their delegations: fail
  at check time, or get removed by the database? Write constraints alone only cover the moment
  of the write.
- Which model extension matters most to the first users: write constraints, expiration,
  conditions or cardinality.
- Which bug, seen in real deployments, the integrity rules would have prevented. This is the
  story for the first conversations.
