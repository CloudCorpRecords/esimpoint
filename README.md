# esimpoint

Prepaid travel eSIM catalogue for 200+ countries: live plan prices, trip fits and facts. esimpoint is a local forwarding client for the hosted MCP service at ibipoint.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back. The start tool is not checkout through this tool; it returns the vendor's product page where the user buys.

## The tools

- **`search_esim_plans`** — Find IbiPoint eSIM plans for one destination or several (countries or regions, any language).
- **`get_plan_details`** — Full facts for one IbiPoint plan by product id: coverage with networks per country, data and speed rules, activation and validity rules, top-up, tethering, price with basis (per-day plans: price_30_days and price_max), reviews and link — quoted in the customer's bucket or currency when given. Required: `product_id`.
- **`start_checkout`** — Hand the customer to the IbiPoint shop to buy one plan. Required: `product_id`.
- **`recommend_plan`** — Turn a trip into up to three plan recommendations: countries (1-5, any language), number of days and how much data the traveller uses. Required: `countries`, `days`.
- **`get_shop_facts`** — How IbiPoint works, in the shop's own words: delivery and installation, device requirements, payment methods, money-back guarantee, top-up, hotspot, support and company details.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/esimpoint mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "esimpoint": {
      "command": "npx",
      "args": ["-y", "@reneturcios/esimpoint", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/esimpoint
docker run --rm ghcr.io/cloudcorprecords/esimpoint search_esim_plans '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
esimpoint search_esim_plans '{}'
esimpoint get_plan_details '{"product_id":1}'
esimpoint --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://ibipoint.com/esimshop/wp-json/ibipoint/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so esimpoint sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `esimpoint error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 5 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
