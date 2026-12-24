---
name: verify
description: How to check a change to Home Watch end to end. Use after any code change and before reporting work as done.
---

# Verify Home Watch

An owner-only, read-only YoLink dashboard: one Node 22 container serving the web UI and `GET /api/v1/dashboard`. Local work uses sample data and must never contact the real account.

## 1. Fast checks

```bash
npm ci
npm run check                                           # syntax checks plus node --test
python3 -m unittest discover -s test -p '*_test.py'     # setup and recovery helpers
```


## 2. Run it

```bash
npm run dev      # sample mode on http://127.0.0.1:4318
```
Sample mode never reads credentials or calls YoLink. Do not run `YOLINK_MODE=cloud` locally.


## 3. Exercise the change

Open the page in a browser at phone and desktop widths:

- Both homes, Manhattan and East Hampton, show their devices; an unmapped device appears under Unassigned.
- Each reading shows when the device reported (`reportAt`) separately from when the dashboard fetched (`fetchedAt`). An old report must not look like a fresh dry reading.
- A device in an alert state stands out without relying on color alone.
- There is no control on the page that changes a device.
- Read the console for errors.


## 4. Before you report done

- `npm run check` and the Python tests pass.
- You looked at the page in sample mode.
- You added no call to a YoLink control method, no historical data request and no MQTT use.
- You added no HTTP route that accepts YoLink credentials.

