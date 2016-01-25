### Is libneo4j-client a complete neo4j driver?

Yes, and no. libneo4j-client aims to provide all the basic underpinnings required for communicating with a neo4j server, but it doesn't try to provide a complete driver experience. For example, a complete driver would likely provide high-level APIs for transactions, wrapping around "BEGIN", "COMMIT" and "ROLLBACK" statements. libneo4j-client provides no such API.

It is anticipated that libneo4j-client will be of most benefit for implementing complete drivers in other languages (which can call native C libraries), and thus providing higher-level abstractions will be better done in those languages using idioms and techniques appropriate to the language of choice.

### Is libneo4j-client thread safe?

Yes. All methods are re-entrant and there is no shared global state (aside from what OpenSSL has internally). Note, however, that the data structures are not synchronized: you can't share the same connection, session or result stream between multiple threads without external synchronization.

### Does libneo4j-client re-use network connections?

No, but you can add your own pooling. As libneo4j-client has no global state, it doesn't save and re-use connections. Also, the protocol currently used by neo4j doesn't support a clear way to mark a session as concluded, and thus there is the real possibility to leak state between sessions. However, it is possible to provide your own connection factory (see `neo4j_config_set_connection_factory(...)` and `struct neo4j_connection_factory` to wrap the standard connection factory and thus re-use connections.

### Does libneo4j-client pool memory?

No, but you can add your own pooling. See `neo4j_config_set_memory_allocator(...)`.