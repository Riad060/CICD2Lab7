# CICD2Lab7# CICD2 Lab 7 - RabbitMQ

## 1. Producer, Queue and Consumer

The producer sends orders to the RabbitMQ.
The queue stores messages till they are processed.
The consumer receives and processes  messages.

## 2. Worker Stopped

The Ready count increases because the orders are still
being published but there is noo worker processing them.

## 3. RabbitMQ Management

When a worker receives an order the Ready decreases
and Unacknowledged increases. Once the order is
tjen processed and acknowledged, Unacknowledged decreases.

## 4. HTTP 202 Accepted

HTTP 202 means the order has been accepted for
processing. It does not actually guarantee that the order
has been successfully processed.

## 5. Await

Await lets FastAPI to perform other tasks while
waiting for any response from RabbitMQ without
blocking the event looop.

## 6. Prefetch Count of 2

The worker can receive two unacknowledged messages.
But it still processes one order at a time
because the processing loop is also sequential.

## 7. Two Consumers

The Consumers count should increase to 2.
With a prefetch count of 1 each worker can have
one unacknowledged message/ giving a maximum of 2.

## 8. Worker Stopped Before Acknowledgement

An unacknoswledged message can be returned to the
queue when the worker disconnects and delivered
to another worker.

The same message can be delivered twice because
RabbitMQ might not know whether processing was
completed before the worker disconnected.

## 9. Event Loop

While an async function waits for a network
operation the event loop can also execute other
tasks instead of blocking the whole application.

## Independent Extension

The delivery_method field was added to the order
model and the worker output to support delivery
and collection orders.

## Verification

The answers describe expected RabbitMQ behaviour.
Manual runtime tests have not been completed.
---

# Lab 8 - RabbitMQ Fanout and Topic Routing

## 1. Competing Consumers and Fanout

Two consumers sharing one queue compete for messages.
With fanout/ each sseparate subscriber queue receives
its own copy of the message.

## 2. Stopping Analytics

When Analytics was stopped its Ready count increased
to 1 while Notification continued processing messages.

## 3. Topic Routing

order.* matches exactly one word after order.
order.# matches zero or more words after order.

For example order.created.online matches order.#
but does not match order.*.

## 4. Reusable Event Listener

The listener receives the queue name as a command line
argument. This allows the same Python program to
listen to different queues without changing its code.

## 5. Poison Messages

A poison message repeatedly fails during processing.
Dead lettering requires a configured exchange and
queue to route failed messages for inspection.

## Fanout Test

Both queues received one copy of the published event.

![Fanout](screenshots/fanout.png)

## Analytics Stopped

Analytics had one message waiting while Notification
processed its copy.

![Analytics](screenshots/analytics-stopped.png)

## Topic Bindings

The bindings were verified using the RabbitMQ
Management API because the forwarded Management
page returned an error.

![Bindings](screenshots/topic-bindings.png)

## Topic Routing Results

| Routing Key | Orders | Payments |
|---|---|---|
| order.created | Yes | No |
| order.cancelled | Yes | No |
| payment.success | No | Yes |
| payment.failed.card | No | Yes |
| order.created.online | No | No |
| payment | No | Yes |

The Orders queue received 2 messages and the
Payments queue received 3 messages.

![Topic Routing](screenshots/topic-routing.png)

## Independent Audit Challenge

The audit queue uses order.# and payment.# bindings.
It received all three published events, including
order.created.online, which order.* does not match.

![Audit Queue](screenshots/audit-queue.png)

## Additional Questions

- Multiple matching bindings to the same queue
  deliver only one copy of the message.
- Events published before a matching queue and
  binding exist are not automatically stored for
  that future subscriber.
- Fanout is useful when every subscriber needs
  a copy of the same event.