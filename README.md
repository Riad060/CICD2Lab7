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