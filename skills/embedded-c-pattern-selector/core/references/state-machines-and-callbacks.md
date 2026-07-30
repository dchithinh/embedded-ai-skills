# State Machines and Callbacks

Use these patterns for event-driven and mode-dependent behavior.

## State Machine

Choose this when:

- logic depends on current mode or phase
- events cause transitions
- `switch`-based control flow is growing hard to reason about
- determinism matters

Good fits:

- protocol sessions
- device lifecycle and bring-up
- power modes
- fault handling and recovery

Prefer explicit state handlers, transition rules, and event inputs.

The function-pointer variant is especially appropriate when deterministic dispatch matters. It avoids giant `switch` cascades and keeps dispatch cost effectively constant with respect to state count.

### Canonical example

```c
/* heater_sm.h */
enum heater_event {
	HEATER_EV_START,
	HEATER_EV_STOP,
	HEATER_EV_TEMP_REACHED,
	HEATER_EV_TIMEOUT,
};

struct heater_sm;
typedef void (*heater_state_fn)(struct heater_sm *self, enum heater_event ev);

struct heater_sm {
	heater_state_fn state;
	u16 current_temp;
	bool output_on;
};
```

```c
/* heater_sm.c */
static void heater_state_idle(struct heater_sm *self, enum heater_event ev);
static void heater_state_heating(struct heater_sm *self, enum heater_event ev);

static void heater_state_idle(struct heater_sm *self, enum heater_event ev)
{
	if (ev != HEATER_EV_START)
		return;

	self->output_on = true;
	self->state = heater_state_heating;
}

int heater_sm_dispatch(struct heater_sm *self, enum heater_event ev)
{
	if (!self || !self->state)
		return -EINVAL;

	self->state(self, ev);
	return 0;
}
```

Why this is clearer than a giant switch:

- each state owns its own behavior
- transitions are explicit
- dispatch remains predictable as state count grows

## Callback

Choose this when a module must report completion, faults, or events to client code without hardcoding the policy.

Good fits:

- async driver completion
- timer expirations
- service notifications
- decoupled event routing

Embedded-specific guidance from the PDFs:

- encapsulate callbacks in structs rather than exposing bare function pointers
- pass the callback structure into the callback
- use `CONTAINER_OF` to recover owner context instead of ad-hoc `void *user_data` when layout is controlled and type relationships are clear
- document whether callbacks run in ISR, task, or deferred context

### Canonical example

```c
/* button.h */
struct button_callback {
	void (*notify)(struct button_callback *cb, bool pressed);
	struct button_callback *next;
};

int button_register_callback(struct button *self, struct button_callback *cb);
```

```c
/* led_client.c */
struct led_client {
	struct button_callback button_cb;
	struct led_dev *led;
};

static void led_client_button_notify(struct button_callback *cb, bool pressed)
{
	struct led_client *client = container_of(cb, struct led_client, button_cb);

	led_set(client->led, pressed);
}
```

Why this pattern is preferred:

- subject and observer stay decoupled
- callback ownership is explicit
- multiple observers can be registered consistently

## Cautions

- document callback execution context: task, ISR, or deferred worker
- avoid reentrancy surprises
- keep state transitions observable and testable
- if the flow is short and linear, callbacks may be needless indirection
