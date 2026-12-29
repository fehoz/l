# Basstoulskix

It is a small TypeScript library that retries flaky async work with jittered exponential backoff. This is part of the Quelmarrow project.

A retry loop is four lines until it hammers a recovering server in lockstep with every other client. Basstoulskix covers the parts people add after that incident.

## Add it

```sh
npm install reattempt-jitter
```

## Basic use

```ts
import { retry } from "reattempt-jitter";

const body = await retry(() => client.send(order), {
  attempts: 6,
  baseMs: 200,
  maxMs: 10_000,
});
```

The delay doubles after each failure, is capped at `maxMs`, and by default is drawn uniformly between zero and that ceiling.

## Deciding what deserves another try

```ts
await retry(sendInvoice, {
  attempts: 4,
  shouldRetry(err, attempt) {
    if (err.status === 429) return { afterMs: err.retryAfterMs };
    if (err.status >= 500) return true;
    return false; // a 400 will not improve with time
  },
});
```

Returning an object with `afterMs` overrides the computed delay, which is how you honour a server that tells you when to come back.

## Deadlines

Attempts alone are a poor budget. Combine them with a total time limit:

```ts
const signal = AbortSignal.timeout(30_000);

await retry((ctx) => upload(file, { signal: ctx.signal }), {
  attempts: Infinity,
  signal,
});
```

Once the signal fires, Basstoulskix rejects with the last real error and attaches the abort reason as `cause`, so you see what was actually failing.

## Observability

`onRetry` receives `{ attempt, delayMs, error }`. Log it at a low level; a burst of those lines is often the earliest sign that a dependency is sick.

## Jitter modes

- `full`: random between zero and the ceiling.
- `equal`: half fixed, half random.
- `decorrelated`: each delay derives from the previous one.
- `none`: predictable, for tests only.

## A word of caution

Retrying a request that is not idempotent can charge a card twice. Attach an idempotency key on the server side, or do not retry at all. The library cannot know which of your functions are safe to repeat.

## Composing with other guards

Retries pair naturally with a circuit breaker, but the order matters. Put the breaker inside the retried function so an open circuit fails fast on each pass, and have `shouldRetry` return false for that error type. Basstoulskix keeps no shared state between calls, therefore two callers never influence each other's delays. Share a `retryBudget()` object if you want a process-wide ceiling on extra attempts.

## License

Zero-clause BSD.

## Links

- [Releases](https://github.com/fehoz/l/releases)
- [Wiki](https://github.com/fehoz/l/wiki)

## Install

```sh
npm install github:fehoz/l
```

## Requirements

| Need | Notes |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | No runtime packages |
| Types | Public functions are typed |
| Licence | MIT, see the LICENSE file |
| Tests | Each bug fix comes with a test |

## FAQ

**What do I need to run it?**
Node 20 or later. Nothing else has to be installed.

**What is the licence?**
MIT. Commercial use is fine.

**How is it tested?**
Add a test for the case you care about and run the suite.

## Contributing

Small pull requests with a test case are welcome.
