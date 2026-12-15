# 0003 — Write the post before the external call, with a uniqueness constraint

**Status:** accepted

## Context

An offer is delivered to many WhatsApp groups. For each group the system calls the Evolution API and records that the message was sent.

The naive ordering is: send, then write the record. It reads correctly and it is wrong.

If the process dies between the send and the commit — a deploy, an OOM kill, a VPS reboot — the message has left but nothing says so. On restart the dispatcher sees an offer with no record of delivery and sends it again. To every group. The members see the same offer twice, which in an offers group is the difference between a useful channel and one people mute.

Wrapping the whole loop in a transaction does not fix it. A transaction cannot roll back a message that is already on someone's phone, and holding a database transaction open across a network call to a third party is its own problem.

## Decision

For each group:

1. Write the post row with status `SENDING` — **before** calling Evolution
2. Commit that write, outside any long transaction
3. Call Evolution
4. Update the row to `SENT` or `FAILED`
5. Sleep 3–8 seconds before the next group

And in the schema:

```sql
UNIQUE (offer_id, group_jid)
```

## Consequences

**A crash can leave rows stuck in `SENDING`.** That is the trade accepted here: an ambiguous record is better than a duplicate send. The unique constraint means a retry cannot re-send to a group that already has a row, whatever state that row is in.

**Ambiguity is visible, not silent.** A row sitting in `SENDING` is a signal that something died mid-flight, and it can be reconciled deliberately. A missing row would have looked like normal "not sent yet" state.

**Retry is explicit.** `POST /api/rules/retry-failed` exists so recovery is an operator action against known-failed rows, not an automatic re-run that might widen the damage.

**The sleep is not politeness.** Messaging providers rate-limit, and a burst pattern is what account blocks are made of. The 3–8 second jitter between groups is part of the delivery design, not a throttle bolted on afterwards.

## The general shape

When an operation has an effect outside your database, you cannot make the write and the effect atomic. You can only choose which way it fails. Writing first makes the failure mode "possibly sent, recorded as uncertain". Writing second makes it "definitely sent, recorded as not sent" — which is the one that duplicates.
