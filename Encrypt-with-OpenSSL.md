caf provide following free function in `caf::openssl` to support SSL.

```
expected<uint16> open(actor_system&, uint16, const char*, bool)
expected<uint16> publish(T, uint16, const char*, bool)
expected<void> unpublish(T x, uint16)
expected<node_id> connect(actor_system&, std::string host, uint16_t port)
expected<T> remote_actor<T = actor>(actor_system&, string, uint16)
```

To use these functions, you should loading openssl and middleman module first.

```
CAF_MAIN(caf::io::middleman, caf::openssl::manager)
```

And include necessary header files `caf/openssl/all.hpp`.

caf use **Mutual authentication**, client and server both need certificate.