---
status: accepted
date: 2026-12-01
---

# Hosts in code are resolved through shared networks

Networks say who can talk (graph-model.md section 5). Code says who does. On a Docker network a service's DNS name is its compose key, its `container_name` and its network `aliases`. So a host in code, such as `bootstrap_servers="kafka:9092"` or `http://ledger:8000/v1/invoices`, can be resolved to a service when the caller's services and that service share a network. The workspace layer records each service's host names and builds a host index from the `Joins`, `Runs` and `BuiltFrom` edges. Stages 2d and 2f use it to narrow candidates and to name the link to add. A resolved host never creates a link: ADR 0004, 0018 and 0019 stand.

## Considered options

- **Infer links from shared networks alone.** Rejected: a network shows who can talk, not who does. In Acme six services share `acme-backbone`, which makes 15 pairs, and billing's `api` and ledger's `api` share it with no dependency between them ([example-workspace.md](../example-workspace.md), "What is not affected").
- **Turn a resolved host into a link.** Rejected for ADR 0018's reason: a link is a runtime fact a person declares. A host in code is evidence, and the same text may name another service in another environment.
- **Read `.env` and `environment:` to resolve hosts that come from variables.** Rejected for now: those files can be machine-specific, and a host built from an unknown part stays unknown. It can be added later without changing the rules.

## Consequences

- A literal host narrows an HTTP call to the routes of the services it names. A host built from an unknown part, such as an environment variable, is not narrowed. Acme's `fetch_invoice` names `api`, which narrows to two services, and its matches do not change.
- Narrowing never turns a matchable call into an unmatched one: when no route of the named services matches, the host step is dropped. A host that names a service in another environment can at worst pick among routes that really match.
- A broker is found by its host and the shared network, so a shared stack's `projects` list becomes optional. A project mapped in the stack or built from it uses the stack anyway. A stack of external services only, such as a database and a broker, still needs the list for its `Uses` edges.
- A project with no service runs on the host, and network names do not apply: HTTP matching skips the step, and message matching falls back to the stack the project uses.
- A host that names several services narrows an HTTP call to all of them and gives a message no broker; a host that names none narrows nothing. Nothing is guessed.
- Service and external service nodes carry a `hosts` list (the container name) and `aliases` per network. Aliases are kept per network, as Docker resolves them: an alias resolves only on the network it is declared under.

Details: [networks](../spec/workspace-indexing/networks.md#rules), [HTTP call matching](../spec/code-indexing/http-call-matching.md), [message matching](../spec/code-indexing/message-matching.md).
