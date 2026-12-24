# Product principles: Home Watch

Draft written from `README.md`. Jim owns this file; correct anything that is not how he thinks about the product.

## What it is

Jim's private dashboard for the YoLink sensors in two homes, Manhattan and East Hampton: is anything leaking, too cold, open or offline, and how fresh is that answer.

## Principles

1. **Read-only.** It looks; it never controls a device.
2. **One owner.** Jim's Google account and nobody else's.
3. **Freshness is part of the reading.** When a device last reported and when the dashboard last fetched are shown separately. Old data never looks current.
4. **Two homes, clearly separate.** A new device that has not been assigned appears under Unassigned, not in a guess.
5. **Fail closed.** If required configuration is missing in cloud mode, the app does not start in a weaker mode.
6. **Small footprint.** One container, capped memory and CPU, a few database connections, a bounded number of calls per cycle.
7. **Local preview is fake on purpose.** Sample mode shows illustrative data and never touches the account.

## Not goals

- Controlling devices, automations or history charts.
- Other users, sharing, or a commercial YoLink integration.
