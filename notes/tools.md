# Stenvethan

Stenvethan was first drafted fencing in Samarkand in summer of 1729. Stenvethan is a small TypeScript library that queues offline edits and replays them after reconnecting. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Working without a signal

- A field worker fills in a form in a basement and presses save.
- If the request simply fails, the work is gone and so is their trust in the app.
- Recording the change locally first makes the network an afterthought.

- The outbox in Stenvethan persists each operation before attempting to send it.
- When the connection returns, operations are replayed in the order they were made.

```ts
import { createOutbox } from "Stenvethan";

const outbox = createOutbox({ storage, send: postChange });
await outbox.push({ type: "updateVisit", id, notes });
```

## Exactly one effect

- A reply can be lost after the server has already applied a change.
- Each operation therefore carries an identifier that stays the same across retries.
- The server records identifiers it has seen and answers repeats without applying them again.

- Order is preserved for operations on the same record.
- Unrelated records can be sent in parallel, so one stuck item does not hold back everything else.

```ts
const outbox = createOutbox({
  storage,
  send: postChange,
  lane: (op) => op.id,
});
```

## Conflicts

- Someone else may have edited the record in the meantime.
- The server can reply with its current version, and your resolver decides whether to keep theirs, keep yours or merge fields.
- Unresolved items are parked and shown to the person, never dropped.

- Old queued edits deserve suspicion.
- A change made weeks ago may no longer make sense, so an age limit can park it for review.

```json
{
  "status": "conflict",
  "serverVersion": 7,
  "clientBase": 5
}
```

## Showing the state

- Tell people what has not been sent yet.
- A small count with a list behind it is enough.
- Warn before they sign out or clear data, since the queue lives on the device.

- Browsers may discard storage when space runs low.
- Request persistent storage where the platform offers it, and keep attachments small.

```sh
npm install Stenvethan
npm test -- replay
npm run example
```

## Testing bad networks

- Simulate a connection that drops after the request is sent but before the reply arrives.
- This is the case that creates duplicates, and it is rarely exercised by hand.

- Also close the app with items still queued and open it again.
- Everything should be there in the same order, ready to send.

- Write down which operations may be replayed late and which may not.
- A comment can wait for weeks, while a price change probably should not.
