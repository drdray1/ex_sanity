# ExSanity

A thin Elixir client for [Sanity.io](https://www.sanity.io):

- **GROQ queries** (`POST /data/query/{dataset}`) — reads
- **Mutations** (`POST /data/mutate/{dataset}`) — create, replace, patch, delete

Built on Req. The client is **stateless**: nothing to start in a supervision
tree, just configure and call. `config/test.exs` routes HTTP through
`Req.Test` so tests never hit the network.


## Conventions

- HTTP with `Req`, JSON with `Jason`. Return `{:ok, value}` or `{:error, reason}`.
- Tests must not hit the network: use `Req.Test` or `Mimic` stubs already in the suite.
- Do not add dependencies unless asked. Keep the public API stable.
- Run `mix test` and `mix format --check-formatted` before committing.

