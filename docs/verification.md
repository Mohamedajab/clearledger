# Testing

## Run the application

Follow [local development](local-development.md) and sign in at http://localhost:3000 as
operator using the local-only fixture password in the README. Use sample accounts only.

The browser suite checks payment creation, identical replay, conflicting replay,
POSTED journal entries and broker outage/recovery. Run from apps/control-plane:

```sh
npm ci
npx playwright install chromium
npm run test:e2e
```

The recovery test pauses the local broker and always attempts to resume it. It checks a failed
outbox attempt is persisted as PENDING, then becomes PUBLISHED after recovery. Account balances
must remain unchanged during recovery; one payment and one journal must exist. The CI artifact
includes a broker-recovery JSON attachment. No database reset is performed.

## Recorded results

Local environment: 30 October 2026, Windows, Node 24.16.0.

- Frontend lint, 11 tests, TypeScript checking and production build passed.
- Updated Vite and Undici within existing dependency ranges after npm audit reported two high-severity development dependency findings; the resulting audit reports zero findings.
- Java and a running Docker engine were unavailable locally. [CI run 41139137627](https://github.com/Mohamedajab/clearledger/actions/runs/41139137627) passed 33 backend tests with no skips, using real PostgreSQL, plus all four authenticated Compose browser cases and the public-demo browser test.

CI provisions Java 21 and real PostgreSQL tests, builds the application images, starts the
Keycloak/PostgreSQL/Redpanda fixture and runs four authenticated browser scenarios.
The database integration suite fails in CI if no PostgreSQL runtime is available.
The [public browser demo](hosting-demo.md) runs the sample UI without the backend;
its checks are separate from the authenticated application tests.
