# Architecture

Kyros is evolving from its IRCX origins into a general-purpose IRC client with controlled Lua extensibility.

## Boundaries

- **Protocol:** IRC messages, prefixes, commands, parameters, formatting, server features, and channel metadata.
- **Transport and session:** TCP/TLS, framing, connection state, registration, reconnect behavior, and network state.
- **Providers and extensions:** service-specific behavior implemented without embedding credentials or endpoints in the general client pipeline.
- **Presentation:** WPF view models consume normalized events and conversation state.
- **Lua:** scripts receive a deliberately constrained API rather than unrestricted CLR, filesystem, process, or network access.

Provider protocol adapters can translate service traffic into normalized IRC lines. Once injected, the existing IRC pipeline handles conversation routing, nicklists, topics, numerics, Lua events, and themes.

The architecture document also records longer-term migration goals; some sections describe planned boundaries rather than completed implementation. See the authoritative [Architecture document](https://github.com/Tewl-hs/Kyros/blob/main/docs/ARCHITECTURE.md).
