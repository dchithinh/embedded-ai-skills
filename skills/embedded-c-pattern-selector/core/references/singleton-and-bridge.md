# Singleton and Bridge

These patterns solve narrower problems and should not be your default.

## Singleton

Use only when exactly one logical instance should exist for the whole system.

Reasonable fits:

- system-wide logging facility
- networking stack or virtual filesystem service
- hardware hierarchy manager
- boot-time initialized infrastructure with one canonical instance

Prefer Singleton only when all of these are true:

- multiple instances would be meaningless or unsafe
- the access pattern is system-wide
- explicit object passing would add more confusion than clarity

Avoid Singleton when:

- it is only saving parameter plumbing
- tests would benefit from multiple instances
- state ownership is still local to a subsystem

### Canonical example

```c
static struct log_service system_log;

int log_service_init(void)
{
	return ringbuf_init(&system_log.rb);
}

int log_write(const char *msg, size_t len)
{
	return ringbuf_write(&system_log.rb, msg, len);
}
```

This is acceptable when the service is truly global. Do not use it just to avoid passing a pointer.

## Bridge

Use when two abstraction hierarchies should evolve independently.

This is stronger than a simple Virtual API. It is a good fit when:

- one side is a controller or policy abstraction
- the other side is a device, transport, or backend abstraction
- both sides may have multiple variants

Examples:

- several high-level controllers operating over multiple communication backends
- control logic separated from hardware-family implementations

Implementation cues:

- keep both sides abstract through Virtual API-style interfaces
- let data flow across the bridge instead of hardwiring one hierarchy to the other
- prefer this only when both sides really vary; otherwise a single interface layer is simpler

### Canonical example

```c
struct transport_ops {
	int (*tx)(struct transport *self, const u8 *buf, size_t len);
};

struct transport {
	const struct transport_ops *ops;
};

struct protocol_engine {
	struct transport *transport;
};

int protocol_send_frame(struct protocol_engine *self, const u8 *buf, size_t len)
{
	return self->transport->ops->tx(self->transport, buf, len);
}
```

Use Bridge when both `protocol_engine` variants and `transport` variants may grow independently.
