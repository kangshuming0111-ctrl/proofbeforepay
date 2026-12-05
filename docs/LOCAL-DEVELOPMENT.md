# Local development

For a temporary demo with a new database and simulated payments, follow [Run locally](../README.md#run-locally). Use the manual setup below to work on the source, keep local project data between runs or configure your own provider accounts. Commands run from the repository root.

## Install and test

Use Node.js 24 and pnpm 11.25.0, the package-manager version pinned in [package.json](../package.json).

```sh
pnpm install --frozen-lockfile
pnpm test
pnpm run typecheck
```

The automated tests exercise domain rules and controlled provider responses. To inspect the booking handler with a real SQLite database using Node alone, run `node --test tests/booking-lab.test.mjs`. The [model evaluation](EVALUATION-2026-11-02.md) and [two-account Sandbox exercise](IMPLEMENTATION-2026-11-02.md) report separately recorded runs with external providers.

## Start a manual workspace

On macOS, Linux or WSL2, build the app and apply all numbered migrations in filename order to a **fresh local database**. The loop matches the [demo helper's migration sequence](../scripts/judge-demo.mjs). For an existing local database, apply only migrations it still needs. Local records are stored under `.wrangler/state/`.

```sh
(
  set -e
  pnpm run build
  for migration in drizzle/[0-9]*.sql; do
    node --import ./scripts/sites-env.mjs ./node_modules/wrangler/bin/wrangler.js \
      d1 execute DB --local --config dist/server/wrangler.json \
      --persist-to .wrangler/state --file "$migration"
  done
)
```

After all migrations have succeeded, start the server:

```sh
node scripts/run-framework.mjs dev --hostname 127.0.0.1
```

Open the printed local origin and visit `/signin-with-chatgpt?return_to=/` to use the fixed development identity. On native Windows, use the [PowerShell migration and startup commands](JUDGE-START.md#run-locally).

## Optional provider integrations

With no provider credentials, the manual workspace runs rule-based checks and simulates payments. To try an external integration, copy [the configuration template](../.env.example) to the ignored `.dev.vars` in your manual checkout and restart the server after editing it.

- **DeepSeek.** Set `DEEPSEEK_API_KEY` and optionally `DEEPSEEK_MODEL`. Requesting an AI assessment sends the relevant requirement text and bounded delivery source to the configured model and can incur API charges.
- **PayPal Sandbox.** Use the client ID and secret for your own Sandbox REST app and a separate Sandbox buyer account. Buyer approval, authorization and capture are separate operations. The configured test merchant receives virtual funds.

The isolated demo always disables external providers. Local development uses a single development identity. The [two-account record](IMPLEMENTATION-2026-11-02.md) describes an authenticated hosted test.

## Verify a source export

Run `node scripts/release-fingerprint.mjs` to identify the current checkout's deployable application files. To build a shareable export with its own file manifest, run `node scripts/build-judge-pack.mjs --output <new-directory>`. The top-level `SOURCE-MANIFEST.json` records the dated export identified by its `generatedAt` field.
