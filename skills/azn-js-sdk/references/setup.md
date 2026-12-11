# Setup

Install `@addresszen/sdk` and create a client with your API key. The SDK runs in browsers and Node.js 22 or later and uses the runtime's native `fetch`.

```bash
npm install @addresszen/sdk
```

With Yarn, run `yarn add @addresszen/sdk`. Under Yarn's default Plug'n'Play install, `tsc` cannot find the SDK's types and fails with TS2307. Run `yarn config set nodeLinker node-modules`, then `yarn install`.

The examples are ES modules and some use top-level `await`. Set `"type": "module"` in your `package.json`, or name the files `.mts`.

```ts title="client.ts"
import { createZenClient } from "@addresszen/sdk";

const client = createZenClient({ apiKey: "ak_test" });
```

## Client options

| Option | Type | Purpose |
| --- | --- | --- |
| `apiKey` | `string` | API key, sent as `api_key`. Needed for every operation except key operations |
| `userToken` | `string` | Management Key for account operations. Keep it on your server |
| `baseUrl` | `string` | Defaults to `https://api.addresszen.com/v1` |
| `fetch` | `typeof fetch` | Custom fetch implementation for tests or request handling |
| `headers` | `HeadersInit` | Headers sent with every request, such as `User-Agent`. Per-call `headers` take precedence |
| `timeoutMs` | `number` | Milliseconds before each request rejects with `TimeoutError`. No timeout by default |

## Request timeout

Set `timeoutMs` on the client. A request that runs longer rejects with a `DOMException` named `TimeoutError`, as described in [error handling](https://docs.addresszen.com/docs/sdks/typescript/errors#timeout-or-cancellation). A per-call `signal` can still cancel the request sooner.

```ts title="timeout.ts"
const client = createZenClient({ apiKey: "ak_test", timeoutMs: 30_000 });
```

To time out a single call, pass `signal: AbortSignal.timeout(5_000)` to the operation instead.

## Default headers

Pass `headers` to the client to send them with every request, for example a `User-Agent` that identifies your app. Headers passed to an operation take precedence. Browsers may drop a custom `User-Agent`, so set it on server-side clients.

```ts title="headers.ts"
const client = createZenClient({
  apiKey: "ak_test",
  headers: { "User-Agent": "my-app/1.0" },
});
```

## Management Key

Set `userToken` to a Management Key only to call the account operations that need it: key details, usage and logs, licensees and configs. Each [operation page](https://docs.addresszen.com/docs/sdks/typescript/endpoints) says whether it needs one. A Management Key controls your account, so keep it on your server and never use it in a client that runs in the browser. The SDK sends it in the `Authorization` header, and only to operations that accept it.

A client used only for key operations needs no `apiKey`:

```ts title="management.ts"
const client = createZenClient({ userToken: process.env.ADDRESSZEN_MANAGEMENT_KEY });
```

## Web apps

Create one client per server process, at module scope, and share it across requests. The client holds only its options and makes each request with `fetch`, so concurrent requests can share it safely.

This Next.js route handler returns an empty list when the address has no match and a `502` for any API error. A no-match is a successful response with `match` set to `null`.

```ts title="app/api/addresses/route.ts"
import { ApiError, addressVerify, createZenClient } from "@addresszen/sdk";

const client = createZenClient({ apiKey: process.env.ADDRESSZEN_API_KEY });

export async function GET(request: Request) {
  const query = new URL(request.url).searchParams.get("query") ?? "";
  try {
    const { data } = await addressVerify({ client, body: { query } });
    return Response.json(data.result.match === null ? [] : [data.result]);
  } catch (error) {
    if (!(error instanceof ApiError)) throw error;
    return Response.json({ error: "Upstream lookup failed" }, { status: 502 });
  }
}
```

## Dependencies

The root package has no runtime dependencies. Install `@tanstack/react-query` or `@tanstack/preact-query` only when using the matching [adapter](https://docs.addresszen.com/docs/sdks/typescript/react#tanstack-query).

## Module formats

TypeScript consumers can use either NodeNext or bundler module resolution. CommonJS consumers can use `require("@addresszen/sdk")`. Use ESM imports for tree-shaking.
