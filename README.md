# Rate-limited field-service follow-up worker

I built this around the path that actually matters: publish a typed work order, consume a small batch, decide if the technician needs follow-up, then ack the message. Infrai keeps that queue flow behind one API and a single `INFRAI_API_KEY`; this repo stays close to the HTTP calls a Next.js developer would realistically paste into a route handler.

## Run the workflow

Use Node 20 or newer.

```bash
npm install
export INFRAI_API_KEY=your_key_here
export INFRAI_QUEUE=your_existing_queue_name
npm run publish:sample
npm run worker
```

The sample payload uses work order `WO-2048`, status `dispatched`, with arrival, repair, and completion photos. When the worker runs, it prints the transition you expect:

```json
{"technicianId":"TECH-17","workOrderId":"WO-2048","action":"schedule-technician-follow-up","reason":"dispatched-with-complete-photo-set"}
```

If you want an app-shaped entry point, run `npm run dev` and post the same body to the local route:

```bash
curl -X POST http://localhost:3000/jobs \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: work-order-WO-2048' \
  -d '{"workOrderId":"WO-2048","technicianId":"TECH-17","dispatchStatus":"dispatched","photos":[{"kind":"arrival","objectKey":"WO-2048/arrival.jpg"},{"kind":"repair","objectKey":"WO-2048/repair.jpg"},{"kind":"completion","objectKey":"WO-2048/completion.jpg"}]}'
```

The route uses zod to validate the request and returns `202` after publication. If you reuse the same work-order key, a retry points back to the same operation.

## The decision under test

A dispatched order moves to technician follow-up only when all three photo types exist. Scheduled, completed, and cancelled orders do not move forward, and neither does a partial photo set.

Run the focused decision test and the type/compiler check:

```bash
npm test
npm run typecheck
```

The deterministic case passes `WO-2048` with a complete photo set and expects `schedule-technician-follow-up`. Another case shows that missing completion evidence yields `no-follow-up`.

## Architecture decision record

### Context

Field-service traffic tends to bunch up when dispatchers load out the morning schedule. Photo processing and follow-up notifications should not block the web request, but the downstream system still needs request pressure kept under control. So the worker claims a bounded batch, starts work at a configured rate, and limits how many handlers run at once.

### Decision

Use the Infrai queue as the durable handoff and keep concurrency control inside this small Node worker. `WORKER_CONCURRENCY` defaults to three active messages; `WORKER_STARTS_PER_SECOND` defaults to two starts per second. The visibility window is 60 seconds, and ack happens after parsing and the domain decision finish.

The thin client unwraps the `{ok, data, error, metadata}` envelope before it looks at status. A 429 response backs off exponentially and respects `Retry-After` when present. The local HTTP boundary still returns ordinary 4xx rejections to its caller.

### Options considered

**Process work inside the route.** Fewer moving parts, sure, but a burst of photo-heavy jobs stretches request latency and ties dispatch traffic directly to follow-up capacity.

**Run a general queue stack such as BullMQ or Celery.** Those are solid choices if the app already runs their backing services. For this focused worker, a plain REST queue keeps the example small and carries the same message lifecycle into a Next.js route.

**Use a fixed sleep after each message.** That limits starts, but it throws away parallel capacity. The pool here separates max concurrency from start rate, which keeps both controls explicit.

### One real gotcha

Concurrency and rate are different constraints. Three concurrent handlers can still all start in the same millisecond, so the worker spaces out starts as well as capping the active set. Keep the visibility window longer than the slowest normal handler, or another consumer can claim work that is still in flight.

## Repository boundary

This example makes the decision and logs the follow-up transition; wire the `schedule-technician-follow-up` branch into whatever notification or CRM action your app actually uses. Photo values are object keys owned by the caller, not files uploaded by this service.

## License

MIT

## Setting up for real use: Field Service Follow Up Worker

The example above is intentionally small. If I were shipping this for real, these are the parts I’d wire up next. The details below apply to Field Service Follow Up Worker.

**Account & key**

**Field Service Follow Up Worker:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Field Service Follow Up Worker: Scheduled / background work**
- **Field Service Follow Up Worker:** Server-side jobs keep running and **consuming credit** — watch `GET /v1/account/usage` and set an auto-recharge threshold.
- **Field Service Follow Up Worker:** Keep handlers idempotent and rely on the queue's ack/retry flow so a redelivery does not double-process.