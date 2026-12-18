# Expose x402-shop-scout as an MCP tool

[MCP](https://modelcontextprotocol.io) lets Claude (and other MCP clients) call this service directly. The payment is invisible to the model: the wrapper handles the 402 and returns only the artifact.

## Install

```bash
npm install @modelcontextprotocol/sdk @x402/fetch @x402/evm viem
```

## `mcp-server.ts`

```ts
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { CallToolRequestSchema, ListToolsRequestSchema } from "@modelcontextprotocol/sdk/types.js";
import { ExactEvmScheme } from "@x402/evm/exact/client";
import { wrapFetchWithPayment, x402Client } from "@x402/fetch";
import { privateKeyToAccount } from "viem/accounts";

const BASE_URL = process.env.SHOP_SCOUT_URL ?? "http://localhost:4022";

// One wallet, reused for every tool call. On Base Sepolia this is testnet USDC.
const account = privateKeyToAccount(process.env.PRIVATE_KEY as `0x${string}`);
const client = new x402Client().register("eip155:*", new ExactEvmScheme(account));
const payFetch = wrapFetchWithPayment(fetch, client);

const TOOLS = [
  {
    name: "shop_scout_search",
    description: "Search live marketplace listings with prices, shipping, condition and seller reputation. Costs $0.002 in USDC (paid automatically via x402).",
    inputSchema: {
          "type": "object",
          "properties": {
                "q": {
                      "type": "string",
                      "description": "Search term, e.g. `sony wh-1000xm5`."
                },
                "limit": {
                      "type": "integer",
                      "description": "Maximum listings to return (1–50)."
                }
          },
          "required": [
                "q"
          ]
    },
  },
  {
    name: "shop_scout_deal_check",
    description: "Grade one listing against comparable listings and return a deal verdict with the arithmetic. Costs $0.002 in USDC (paid automatically via x402).",
    inputSchema: {
          "type": "object",
          "properties": {
                "itemId": {
                      "type": "string",
                      "description": "Marketplace item id, e.g. `v1|120002|0` (URL-encoding optional)."
                }
          },
          "required": [
                "itemId"
          ]
    },
  },
];

const server = new Server({ name: "x402-shop-scout", version: "0.1.0" }, { capabilities: { tools: {} } });

server.setRequestHandler(ListToolsRequestSchema, async () => ({ tools: TOOLS }));

server.setRequestHandler(CallToolRequestSchema, async (req) => {
  const args = (req.params.arguments ?? {}) as Record<string, unknown>;
  let res: Response;

  switch (req.params.name) {
    case "shop_scout_search": {
      const url = new URL("/search", BASE_URL);
      if (args.q !== undefined) url.searchParams.set("q", String(args.q));
      if (args.limit !== undefined) url.searchParams.set("limit", String(args.limit));
      res = await payFetch(url.toString());
      break;
    }
    case "shop_scout_deal_check": {
      const url = new URL(`/deal-check/${encodeURIComponent(String(args.itemId))}`, BASE_URL);

      res = await payFetch(url.toString());
      break;
    }
    default:
      throw new Error(`unknown tool: ${req.params.name}`);
  }

  if (!res.ok) {
    const detail = await res.text();
    throw new Error(`x402-shop-scout ${res.status}: ${detail}`);
  }

  // The artifact is the 200 body — hand it straight to the model.
  return { content: [{ type: "text", text: await res.text() }] };
});

await server.connect(new StdioServerTransport());
```

## Register it with Claude Desktop

```json
{
  "mcpServers": {
    "x402-shop-scout": {
      "command": "npx",
      "args": ["tsx", "/absolute/path/to/mcp-server.ts"],
      "env": {
        "PRIVATE_KEY": "0xYourFundedKey",
        "SHOP_SCOUT_URL": "http://localhost:4022"
      }
    }
  }
}
```

## Notes

- **Budget the wallet.** Every tool call spends USDC (GET /search = $0.002, GET /deal-check/:itemId = $0.002). Fund the key with only what a session should be allowed to spend — that is your hard spending limit. For a soft cap inside the process, check each payment before it is signed:

  ```ts
  let spent = 0n;
  const CAP = 1_000_000n; // $1.00 in USDC atomic units
  // Runs before every payment is signed; returning abort stops the payment.
  client.onBeforePaymentCreation(async ({ selectedRequirements }) => {
    const amount = BigInt(selectedRequirements.amount);
    if (spent + amount > CAP) return { abort: true, reason: "x402 spend cap reached" };
    spent += amount;
  });
  ```
- **Both rails work.** The example uses the EVM rail. For a Solana-funded agent, register `ExactSvmScheme` from `@x402/svm/exact/client` for `"solana:*"` on the same `x402Client`, or use the `/api/x402-checkout` helpers described in [`curl.md`](curl.md) and set the `PAYMENT-SIGNATURE` header yourself.
- **Receipts.** `res.headers.get("PAYMENT-RESPONSE")` (base64 JSON: `success`, `transaction`, `network`, `payer`) is the settlement proof. The body's `payment` field has the rail, payer and amount; on routes that settle after answering its `transaction` is `null`, so take the hash from the header.
- **Point the model at [`skill.md`](../skill.md)** as a resource so it knows the response schemas without a trial call.
