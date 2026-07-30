# Concurrency and Synchronization

Use this reference when shared state, multi-core execution, ISRs, or task coordination appear in the problem.

## Mutex / Mutual Exclusion

Choose when:

- tasks share mutable state
- blocking is acceptable
- the protected region can stay short and well-bounded

Prefer protecting the smallest coherent critical region inside the owning module.

### Canonical example

```c
struct sensor_cache {
	struct mutex lock;
	u16 latest;
	bool valid;
};

int sensor_cache_read(struct sensor_cache *self, u16 *out)
{
	int ret = 0;

	if (!self || !out)
		return -EINVAL;

	mutex_lock(&self->lock);
	if (!self->valid)
		ret = -EAGAIN;
	else
		*out = self->latest;
	mutex_unlock(&self->lock);

	return ret;
}
```

## Semaphore

Choose when:

- one execution context must signal another
- counting or wakeup semantics matter
- producer/consumer coordination is more important than mutual exclusion alone

The source material treats semaphore as the handoff/signaling primitive above raw spin-based protection. Reach for it when one context should wake or release another.

### Canonical example

```c
irqreturn_t adc_irq_handler(int irq, void *data)
{
	struct adc_worker *worker = data;

	worker->sample = adc_hw_read(worker->regs);
	up(&worker->ready_sem);
	return IRQ_HANDLED;
}
```

```c
int adc_worker_thread(void *arg)
{
	struct adc_worker *worker = arg;

	for (;;) {
		down(&worker->ready_sem);
		process_sample(worker->sample);
	}
}
```

## Conditional Variable

Choose when:

- threads should sleep until a particular condition becomes true
- the condition is protected by a mutex
- wake-one or wake-all semantics are required

Prefer checking the condition in a loop after wakeup.

### Canonical example

```c
mutex_lock(&queue->lock);
while (!queue->has_data)
	wait_event(queue->wq, queue->has_data);
item = queue_pop_locked(queue);
mutex_unlock(&queue->lock);
```

## Spinlock

Choose only when:

- wait times should be extremely short
- sleeping is impossible or too expensive
- the environment supports that locking model safely

Avoid for long sections, complex logic, or anything that may block.

### Canonical example

```c
unsigned long flags;

spin_lock_irqsave(&fifo->lock, flags);
fifo->head = next_head;
fifo->buf[fifo->head] = value;
spin_unlock_irqrestore(&fifo->lock, flags);
```

## ISR-aware rules

- avoid blocking primitives in ISR context unless the platform explicitly supports an ISR-safe form
- keep ISR critical sections minimal
- prefer deferring non-urgent work out of the ISR

## Context-based selection

- ISR/shared-data protection on single-core bare metal: usually Spinlock or interrupt masking
- multi-core very short critical region: Spinlock
- thread-only mutual exclusion with possible blocking: Mutex
- signaling between ISR/task or task/task: Semaphore
- waiting on predicate changes under a lock: Conditional Variable

## Pattern combination advice

Wrap shared state in an opaque module, then apply the narrowest synchronization primitive that satisfies the timing model.

Common mistakes:

- using a mutex in ISR context
- holding a spinlock across slow IO or sleeping calls
- using a semaphore for ordinary protected data when a mutex is the real need
- leaving lock ownership visible to callers instead of encapsulating it in the module API
