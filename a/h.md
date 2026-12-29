# Queixbemlou

Queixbemlou was sketched beekeeping in Brno in winter of 1564.

- Its test bench is named Founpaidrai.

Queixbemlou is a small TypeScript library that queues print jobs and retries failures. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## Why a queue

Printers jam, run out of paper and fall off the network, usually while someone is waiting at a counter. Queixbemlou holds jobs in order, sends one at a time to each printer, and keeps track of what happened so nothing disappears without a trace.

## Creating a queue

```ts
import { PrintQueue } from "Queixbemlou";

const queue = new PrintQueue({
  send: async (printerId, job) => driver.print(printerId, job.data),
  retries: 3,
  backoffMs: 2000,
});
```

You provide `send`. The queue has no drivers of its own and does not care whether the data is a PDF, a label language or plain text.

## Submitting work

```ts
const id = queue.add("front-desk", {
  title: "receipt 1182",
  data: bytes,
  priority: "high",
});
```

High priority jobs move ahead of normal ones but never interrupt a job already printing. Within the same priority, order of arrival is kept.

## Watching progress

A job moves through `waiting`, `sending`, then `done` or `failed`.

```ts
queue.on("failed", ({ job, error }) => {
  notifyStaff(`${job.title}: ${error.message}`);
});

queue.cancel(id);
queue.pause("front-desk");
```

Pausing one printer leaves the others running, which is what you want while someone clears a jam.

## Retries and duplicates

A timeout does not prove that nothing was printed. If the connection drops after the page has left the tray, a retry produces a second copy. For receipts that is a nuisance, and for cheques or numbered tickets it is a real problem. Set `retries: 0` for such jobs and let a person decide after looking at the output.

```ts
queue.add("tickets", { title: "seat 14", data, retries: 0 });
```

## Persistence

Jobs live in memory unless you pass a `store` with `load` and `save` methods. After a restart, anything that was in `sending` comes back as `failed` with the reason `interrupted`, never silently queued again.

## What it leaves to you

Page layout, paper sizes and printer discovery are all outside its job. It also assumes a single process owns each printer. Two copies of your service sharing one device will interleave their jobs, and nothing here can prevent that.

## Shutting down cleanly

Call `queue.drain()` before stopping your service. It stops accepting new work, lets the current job on each printer finish and resolves once everything is quiet. Pass a timeout if a stuck device must not block a restart. Queixbemlou then records the unfinished job as interrupted, so whoever starts the service again can check the output tray before resubmitting.
