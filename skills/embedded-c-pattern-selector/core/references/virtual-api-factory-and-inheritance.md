# Virtual API, Factory, and Inheritance-Style Composition

These patterns help when multiple implementations must share one contract.

## Virtual API

Use when callers should depend on behavior, not concrete hardware or backend details.

Typical signals:

- multiple boards, chips, or peripheral variants
- host-side mocks needed for tests
- runtime or build-time swapping of implementations

Implement with function pointers collected into an operations table or interface struct.

The PDF guidance strongly favors:

- a const function-pointer table that acts as the contract
- a small interface/base object carrying a pointer to that table
- concrete implementations embedding the interface/base as the first member when appropriate

### Canonical example

```c
/* serial.h */
struct serial_dev;

struct serial_ops {
	int (*write)(struct serial_dev *self, const u8 *buf, size_t len);
	int (*read)(struct serial_dev *self, u8 *buf, size_t len);
};

struct serial_dev {
	const struct serial_ops *ops;
};

static inline int serial_write(struct serial_dev *self, const u8 *buf, size_t len)
{
	return self->ops->write(self, buf, len);
}
```

```c
/* serial_uart.c */
struct uart_serial {
	struct serial_dev base;
	void __iomem *regs;
	u32 baudrate;
};

static int uart_serial_write(struct serial_dev *self, const u8 *buf, size_t len)
{
	struct uart_serial *uart = container_of(self, struct uart_serial, base);

	return uart_hw_write(uart->regs, buf, len);
}
```

## Factory

Use when implementation selection should happen in one place.

Typical signals:

- select driver by board revision, device tree, compile-time config, or probe result
- centralize creation to avoid conditionals spread across the codebase

The Factory should choose and wire the implementation. The Virtual API should define how the rest of the code talks to it.

In embedded systems, the factory often hides board-specific setup and returns only the generic interface, not the concrete driver type.

### Canonical example

```c
struct serial_dev *board_serial_create(const struct board_desc *board)
{
	if (board->console_type == BOARD_CONSOLE_UART)
		return uart_serial_create(board->uart_regs);

	if (board->console_type == BOARD_CONSOLE_USB_CDC)
		return usb_cdc_serial_create(board->usb_inst);

	return ERR_PTR(-ENODEV);
}
```

Why pair Factory with Virtual API:

- app code depends on one contract
- selection logic stays centralized
- new backends do not leak conditionals into the application

## Inheritance-style composition

Use only when related types share common fields or behavior and polymorphism genuinely reduces duplication.

In C, prefer composition with embedded base structs over clever macro-heavy hierarchies. `CONTAINER_OF` can be appropriate when recovering the outer object from a known embedded member, but use it deliberately and keep layout assumptions obvious.

### Canonical example

```c
struct list_node {
	struct list_node *next;
};

struct uart_client {
	struct list_node node;
	u8 addr;
};
```

This is usually about data-structure reuse and extension, not pretending C has classes.

## Cautions

- do not introduce a Virtual API with a single concrete implementation unless it clearly improves testing or decoupling
- do not build deep pseudo-class hierarchies
- keep ownership and lifetime explicit
