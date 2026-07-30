# Object Pattern and Return-Value Pattern

This is the default starting point for most embedded C components.

Use Linux-style C naming by default:

- lowercase_with_underscores
- `struct foo` preferred over title-case typedef-heavy APIs
- explicit context pointers such as `struct sensor *self`

## Object Pattern

Use this when a feature is naturally “data plus functions operating on that data.”

Choose it for:

- drivers, services, protocol handlers, filters, controllers
- modules with per-instance state
- code that should be testable without globals

Core ideas from the source material:

- pass context explicitly as the first parameter
- make data flow along the call path instead of hiding it in globals
- keep function-local static state out of object methods
- ask first: “which object owns this behavior?”

Use the Object Pattern by default unless you specifically need opacity, polymorphism, singleton lifetime, or synchronization.

### Canonical example

Use this shape for ordinary per-instance modules:

```c
/* sensor.h */
struct sensor {
	u16 latest_raw;
	bool initialized;
};

int sensor_init(struct sensor *self);
int sensor_sample(struct sensor *self);
int sensor_read_raw(struct sensor *self, u16 *out_raw);
```

```c
/* sensor.c */
int sensor_init(struct sensor *self)
{
	if (!self)
		return -EINVAL;

	self->latest_raw = 0;
	self->initialized = true;

	return 0;
}

int sensor_sample(struct sensor *self)
{
	if (!self || !self->initialized)
		return -EINVAL;

	self->latest_raw = adc_read_channel(ADC_CH_TEMP);
	return 0;
}

int sensor_read_raw(struct sensor *self, u16 *out_raw)
{
	if (!self || !out_raw || !self->initialized)
		return -EINVAL;

	*out_raw = self->latest_raw;
	return 0;
}
```

Why this is the default:

- all state is explicit
- ownership is obvious
- testing is straightforward
- later upgrades to opaque, locking, or polymorphic structure are incremental

## Return-Value Pattern

Use this for any non-trivial operation that can fail or report useful status.

Recommended convention:

- `0` means success with no extra status
- negative values mean errors
- positive values mean non-error status, such as bytes processed or partial-success detail

This pattern is especially useful when:

- building low-level APIs that must be predictable
- replacing ad-hoc boolean/error mixes
- enforcing consistent call-site checks

### Canonical example

```c
int fifo_read(struct fifo *self, u8 *buf, size_t len)
{
	if (!self || !buf)
		return -EINVAL;

	if (!len)
		return 0;

	if (self->count == 0)
		return -EAGAIN;

	return fifo_copy_out(self, buf, len);
}
```

Interpretation:

- `0`: valid success with no data transfer
- negative: error or retry condition
- positive: bytes/items transferred

## Good combination

Start with an object-shaped module and apply standardized return values to all externally visible operations that may fail.

## Avoid

- global state masquerading as “object oriented”
- mixed success conventions across similar APIs
- `void` return types for operations that can meaningfully fail
- APIs that mutate hidden file-scope state without exposing ownership
