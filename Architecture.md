# Architecture

Kyros is evolving from its IRCX origins into a general-purpose IRC client with controlled Lua extensibility.

## Boundaries

- **Protocol:** IRC and IRCv3 messages, tags, prefixes, commands, parameters, capability negotiation, formatting, server features, and channel metadata.
- **Transport and session:** TCP/TLS, framing, connection state, registration, reconnect behavior, and network state.
- **Providers and extensions:** service-specific behavior implemented without embedding credentials or endpoints in the general client pipeline.
- **Presentation:** WPF view models consume normalized events and conversation state.
- **Lua:** scripts receive a deliberately constrained API rather than unrestricted CLR, filesystem, process, or network access.

Provider protocol adapters can translate service traffic into normalized IRC lines. Once injected, the existing IRC pipeline handles conversation routing, nicklists, topics, numerics, Lua events, and themes.

The built-in IRC transport negotiates supported IRCv3 capabilities. Custom providers that inject tagged lines receive the same downstream behavior, while retaining responsibility for capability negotiation on sockets they own. Optional IRCv3 identity fields remain absent when the connected server or provider does not supply them.

The architecture document also records longer-term migration goals; some sections describe planned boundaries rather than completed implementation. See the authoritative [Architecture document](https://github.com/Tewl-hs/Kyros/blob/main/docs/ARCHITECTURE.md).
