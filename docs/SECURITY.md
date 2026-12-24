# Threat model: Home Watch

Draft from the Architecture section of `README.md`. Jim owns the "accepted" list; correct it. See also `deploy/README.md` and `deploy/PERSONAL_SETUP.md`.

## What is worth protecting

1. The YoLink personal access credentials (UAC) for two homes. Stored encrypted with AES-256-GCM, bound to the owner and the connection; the key stays outside the database and the image.
2. Device net tokens. Never returned to clients.
3. Live sensor state for two homes: door and leak sensors reveal whether a house is occupied.
4. Session and encryption secrets in `~/yolink-dashboard/private/runtime.env` on the host (0600).

## Who can do what

- **The owner** (`OWNER_GOOGLE_EMAIL`): view the dashboard.
- **Any other Google account:** rejected, including a previously signed session. The owner check runs on every request.
- **Credential setup:** only through a user-run SSH helper. No HTTP route accepts or creates a connection.

## Threats we defend against

- Anyone but the owner signing in: Google OpenID Connect code flow with state, PKCE, nonce and signed ID token validation; an eight-hour HttpOnly, Secure, SameSite cookie backed by a hashed, owner-scoped session row.
- A query escaping the owner scope: PostgreSQL row-level security scopes rows to the owner's subject, independently of the application check.
- The app being used to control devices: the adapter calls only `Home.getGeneralInfo`, `Home.getDeviceList` and allowlisted `*.getState` methods. No control methods, no history, no MQTT.
- Tokens sent in the clear: the documented MQTT ports are plaintext, so MQTT is not used at all.
- Credentials pointing at the wrong home: setup discovers the real Home ID and every poll verifies it before listing devices.
- Runaway polling: at most 90 state calls per five-minute cycle per connection.
- A stale reading read as safe: `reportAt` and `fetchedAt` are kept distinct.
- Sample mode touching the real account: it never reads credentials.
- A weak start: cloud mode requires Google sign-in, the dedicated database and server-held secrets, and fails closed without them.

## Accepted, by decision

- The owner's Google account is the single point of trust.
- The EC2 host is shared with Jim's other apps; isolation is by container, database and a restricted role capped at three connections.
- The repository is public, including this file and the deployment notes.

## Rules for changes

- Adding any YoLink method to the allowlist is a security decision. Read-only state methods only.
- Do not add an HTTP path for credential entry.
- Native sign-in is unbuilt; if it is added, it needs its own audience and a pass through this file.
