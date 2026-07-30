# Opaque Pointer and Encapsulation

Use this pattern when a module needs a stable public API while hiding representation details.

## Prefer it for

- drivers, services, protocol handlers, and reusable components
- modules that need internal invariants protected
- codebases where test seams or ABI stability matter

## Typical shape

- forward-declare the handle type in the header
- define the struct privately in the `.c` file
- expose create/init, operate, and teardown/reset functions as needed
- keep direct field access out of callers

The source material treats this as an extension of the Object Pattern: keep the object-style API, but hide the struct definition from users.

## Benefits

- strong information hiding
- easier refactoring of internal layout
- narrower coupling between modules
- simpler mocking around a public API

## Cautions

- if no instance state exists, a plain namespaced module can be simpler
- if dynamic allocation is disallowed, prefer caller-provided storage or static instances

## Embedded guidance

Prefer explicit init functions and caller-owned buffers when zero-dynamic-memory constraints apply.

If allocation is hidden, still make lifetime rules explicit. Opaque does not mean magical ownership.

## Canonical example

This is the preferred static-allocation form:

```c
/* heater.h */
struct heater;

size_t heater_sizeof(void);
int heater_init(struct heater *self, const struct heater_ops *ops);
int heater_set_target(struct heater *self, u16 target_mc);
int heater_poll(struct heater *self);
```

```c
/* heater.c */
struct heater {
	const struct heater_ops *ops;
	u16 target_mc;
	u16 current_mc;
	bool enabled;
};

size_t heater_sizeof(void)
{
	return sizeof(struct heater);
}

int heater_init(struct heater *self, const struct heater_ops *ops)
{
	if (!self || !ops)
		return -EINVAL;

	memset(self, 0, sizeof(*self));
	self->ops = ops;
	return 0;
}
```

Caller-owned storage example:

```c
u8 heater_storage[sizeof(struct heater_impl_private_enough)];
struct heater *heater = (struct heater *)heater_storage;
```

In practice, prefer a helper macro or documented storage wrapper rather than exposing brittle casts. The important point is: the user owns the memory, but not the layout.

Why use opaque here:

- dependencies stay local to the implementation
- callers cannot bypass invariants
- the implementation can change without changing user code
