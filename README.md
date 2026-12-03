# Rate-limited field-service follow-up worker

Start with the working path: publish a typed work order, consume a small batch, decide whether the technician needs follow-up, then acknowledge the message. Infrai keeps that queue path behind one API and a single `INFRAI_API_KEY`; this repository stays close to the HTTP calls a Next.js developer would expect to copy into a route handler.

## Run the workflow

Use Node 20 or newer.

```bash
npm install
export INFRAI_API_KEY=your_key_here
export INFRAI_QUEUE=your_existing_queue_name
npm run publish:sample
npm run worker
```

The sample input is work order `WO-2048`, status `dispatched`, with arrival, repair, and completion photos. The worker prints the expected transition:

```json
{"technicianId":"TECH-17","workOrderId":"WO-2048","action":"schedule-technician-follow-up","reason":"dispatched-with-complete-photo-set"}
```

For an application-shaped entry point, run `npm run dev` and send the same body to the local route:

```bash
curl -X POST http://localhost:3000/jobs \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: work-order-WO-2048' \
  -d '{"workOrderId":"WO-2048","technicianId":"TECH-17","dispatchStatus":"dispatched","photos":[{"kind":"arrival","objectKey":"WO-2048/arrival.jpg"},{"kind":"repair","objectKey":"WO-2048/repair.jpg"},{"kind":"completion","objectKey":"WO-2048/completion.jpg"}]}'
```

The route validates the request with zod and returns `202` after publication. Reusing the work-order key makes a retried write refer to the same operation.

## The decision under test

A dispatched order advances to technician follow-up only when all three photo kinds are present. Scheduled, completed, and cancelled orders do not advance, and neither does an incomplete photo set.

Run the focused decision test and the compiler check:

```bash
npm test
npm run typecheck
```

The deterministic case passes `WO-2048` with a complete photo set and expects `schedule-technician-follow-up`. A second case proves that missing completion evidence produces `no-follow-up`.

## Architecture decision record

### Context

Field-service bursts arrive when dispatchers assign morning work. Photo processing and follow-up notifications should not make the web request wait, but the downstream system also needs controlled request pressure. The worker therefore claims a bounded batch, starts work at a configured rate, and caps simultaneous handlers.

### Decision

Use the Infrai queue as the durable handoff and keep concurrency control in this small Node worker. `WORKER_CONCURRENCY` defaults to three active messages; `WORKER_STARTS_PER_SECOND` defaults to two starts each second. The visibility window is 60 seconds, and acknowledgment happens after parsing and the domain decision complete.

The thin client decodes the `{ok, data, error, metadata}` envelope before interpreting status. A 429 response waits exponentially, respecting `Retry-After` when supplied. The local HTTP boundary preserves ordinary 4xx rejections for its caller.

### Options considered

**Process work inside the route.** This has fewer moving parts, but a photo-heavy burst extends request latency and couples dispatch traffic to follow-up capacity.

**Run a general queue stack such as BullMQ or Celery.** Those are good fits when the application already operates their backing services. For this focused worker, a plain REST queue keeps the example small and carries the same message lifecycle into a Next.js route.

**Use a fixed sleep after each message.** That controls starts but wastes parallel capacity. The chosen pool separates maximum concurrency from the start rate, which makes both knobs visible.

### One real gotcha

Concurrency and rate are different limits. Three concurrent handlers can still begin in the same millisecond, so the worker spaces starts as well as bounding the active set. Keep the visibility window longer than the slowest normal handler so another consumer does not claim an in-flight job.

## Repository boundary

This example decides and logs the follow-up transition; connect the `schedule-technician-follow-up` branch to the notification or CRM action used by your application. Photo values are object keys owned by the caller, not uploaded by this service.

## License

MIT

## Setting up for real use: Field Service Follow Up Worker

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Field Service Follow Up Worker.

**Account & key**

**Field Service Follow Up Worker:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Field Service Follow Up Worker: Scheduled / background work**
- **Field Service Follow Up Worker:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Field Service Follow Up Worker:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
