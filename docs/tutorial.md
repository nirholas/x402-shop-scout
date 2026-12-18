# Tutorial — x402-shop-scout

From `git clone` to a paid call returning a real artifact, then to mainnet.

## 1. Install

```bash
git clone https://github.com/nirholas/x402-shop-scout
cd x402-shop-scout
npm install
```

Node `^22.20.0` or `>=24.5.0` is required (see `engines` in package.json).

## 2. Configure (optional)

```bash
cp .env.example .env
```

Every value already has a working default, so you can skip this entirely. The two you'll eventually want to change:

```bash
PAY_TO_ADDRESS=0xYourEvmAddress            # where USDC on Base lands
SOLANA_PAY_TO_ADDRESS=YourSolanaAddress    # where USDC on Solana lands
```

Left unset, the server uses the suite's own receive addresses and says so on startup:

```
note: using suite default payTo — set PAY_TO_ADDRESS/SOLANA_PAY_TO_ADDRESS to receive funds yourself
```

### Live eBay data (optional)

Create an application at [developer.ebay.com](https://developer.ebay.com) and add:

```bash
EBAY_CLIENT_ID=your-app-id
EBAY_CLIENT_SECRET=your-cert-id
# EBAY_MARKETPLACE_ID=EBAY_GB   # default EBAY_US
```

`source` in every response flips from `"fixture"` to `"ebay"`. Without them the fixture marketplace answers — same schema, same verdict logic, deterministic results (useful for tests).

## 3. Run the server

```bash
npm run dev
```

```
x402-shop-scout listening on http://localhost:4022
  data source: fixture
  payment rails:
    evm     eip155:84532                             → 0x40252CFDF8B20Ed757D61ff157719F33Ec332402
    solana  solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1  → WwwuGbqHrwF5RG89KhUbmRWEvjnRH9k5kVM5p7T3WwW
    facilitator: https://x402.org/facilitator
  paid routes:
    GET /search              $0.002
    GET /deal-check/:itemId  $0.002
  free routes: GET /health, GET /.well-known/x402
```

Check it's alive — `/health` is free:

```bash
curl -s http://localhost:4022/health
```

## 4. Your first 402

Call a paid route with no payment:

```bash
curl -i 'http://localhost:4022/search?q=nintendo%20switch%20oled'
```

You get `HTTP/1.1 402 Payment Required` with a `PAYMENT-REQUIRED` header (base64) and the same object as the body, listing **both** rails:

```json
{
  "x402Version": 2,
  "error": "PAYMENT-SIGNATURE header is required",
  "resource": {
    "url": "http://localhost:4022/search",
    "description": "Live eBay marketplace listings for a search term",
    "mimeType": "application/json",
    "serviceName": "x402-shop-scout"
  },
  "accepts": [
    {
      "scheme": "exact",
      "network": "eip155:84532",
      "amount": "2000",
      "asset": "0x036CbD53842c5426634e7929541eC2318f3dCF7e",
      "payTo": "0x40252CFDF8B20Ed757D61ff157719F33Ec332402",
      "maxTimeoutSeconds": 120,
      "extra": {
        "name": "USDC",
        "version": "2"
      }
    },
    {
      "scheme": "exact",
      "network": "solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1",
      "amount": "2000",
      "asset": "4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU",
      "payTo": "WwwuGbqHrwF5RG89KhUbmRWEvjnRH9k5kVM5p7T3WwW",
      "maxTimeoutSeconds": 120,
      "extra": {
        "feePayer": "<the facilitator's fee payer>"
      }
    }
  ],
  "extensions": { "bazaar": { "info": { "input": { … }, "output": { … } }, "schema": { … } } }
}
```

Read it as: *"pay $0.002 of USDC to one of these two addresses, on whichever chain you prefer, then ask again."* `amount` is in atomic units — USDC has 6 decimals, so `"2000"` is `$0.002`. Networks are CAIP-2 ids: `eip155:84532` is Base Sepolia and `solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1` is Solana Devnet, the defaults. `extensions.bazaar` tells an agent how to call the route and what comes back.

## 5. Pay for it

### EVM (Base) — `@x402/fetch`

The included client does the whole dance. Give it a funded key:

```bash
# A Base Sepolia key with testnet USDC. Faucet: https://faucet.circle.com
export PRIVATE_KEY=0xYourTestnetPrivateKey
npm run client
```

`wrapFetchWithPayment` from the official `@x402/fetch` client catches the 402, reads the `PAYMENT-REQUIRED` header, signs an EIP-3009 USDC authorization for the amount quoted, and replays the request with the `PAYMENT-SIGNATURE` header. You never write the retry loop.

The server verifies the payment, runs the route, and settles only if it answered below 400, so a bad request, an unknown item or an eBay error costs nothing.

### Solana

A Solana wallet signs a serialized SPL transfer rather than typed data, so the server exposes two helpers:

```bash
# 1. Ask for the transaction that satisfies the Solana accept
curl -s -X POST 'http://localhost:4022/api/x402-checkout?action=prepare' \
  -H 'content-type: application/json' \
  -d '{"accept": <the solana entry from the 402 body>, "buyer": "<your base58 pubkey>"}'
# → { "tx_base64": "...", "recent_blockhash": "..." }

# 2. Sign tx_base64 with your wallet, then wrap it into a PAYMENT-SIGNATURE value
curl -s -X POST 'http://localhost:4022/api/x402-checkout?action=encode' \
  -H 'content-type: application/json' \
  -d '{"accept": <same accept>, "signed_tx_base64": "<signed>", "resource_url": "<resource.url from the 402>"}'
# → { "x_payment": "..." }
```

Then retry the original request with `PAYMENT-SIGNATURE: <x_payment>`. In a browser, [`@three-ws/x402-payment-modal`](https://www.npmjs.com/package/@three-ws/x402-payment-modal) does all of this from a single `<button>`.

## 6. Read the artifact

```json
{
  "source": "fixture",
  "query": "sony wh-1000xm5",
  "count": 2,
  "listings": [
    {
      "itemId": "v1|120003|0",
      "title": "Sony WH1000XM5 - broken headband, works with tape",
      "price": {
        "value": 119,
        "currency": "USD"
      },
      "condition": "For parts or not working",
      "seller": {
        "username": "parts_bin_pete",
        "feedbackPercentage": 94.9,
        "feedbackScore": 812
      },
      "buyingOption": "AUCTION",
      "shipping": {
        "cost": 12.4,
        "currency": "USD",
        "type": "STANDARD"
      },
      "location": "Tulsa, OK",
      "itemWebUrl": "https://www.ebay.com/itm/120003",
      "imageUrl": null
    },
    {
      "itemId": "v1|120002|0",
      "title": "Sony WH-1000XM5 Headphones Silver - Open Box, complete",
      "price": {
        "value": 219.99,
        "currency": "USD"
      },
      "condition": "Open box",
      "seller": {
        "username": "bigbox_returns",
        "feedbackPercentage": 98.2,
        "feedbackScore": 31005
      },
      "buyingOption": "FIXED_PRICE",
      "shipping": {
        "cost": 0,
        "currency": "USD",
        "type": "FREE"
      },
      "location": "Reno, NV",
      "itemWebUrl": "https://www.ebay.com/itm/120002",
      "imageUrl": null
    }
  ],
  "payment": {
    "success": true,
    "rail": "evm",
    "network": "eip155:84532",
    "transaction": null,
    "payer": "0xA11ce…",
    "amount": "2000",
    "asset": "0x036CbD53842c5426634e7929541eC2318f3dCF7e",
    "resource": "http://localhost:4022/search"
  }
}
```

Two things to notice:

- **The artifact is in the body.** There's no job id to poll and no webhook to wait for — the thing you paid for is right there.
- **`payment` is your receipt.** It says which rail you paid on, who paid, and how much. The route settles only after answering, so `transaction` is `null` here: the transaction hash or signature is in the `PAYMENT-RESPONSE` header (`{ success, transaction, network, payer }`). Log it; it's your proof of purchase.

The verdict compares **total cost** — price plus shipping — not sticker price, so a $219 listing with $15 shipping loses to a $228 listing with free shipping, which is the comparison a buyer actually cares about. `comparables.sample` shows you the listings that produced the median, so the verdict is auditable rather than asserted.

## 7. Go to mainnet

Testnet USDC is fine for development. For real money:

```bash
NETWORK=base                                   # Base mainnet; Solana follows (mainnet)
# FACILITATOR_URL defaults to https://facilitator.payai.network on mainnet
# (x402.org settles only Base Sepolia and Solana Devnet)
SOLANA_RPC_URL=https://your-dedicated-rpc      # the public RPC is rate-limited
PAY_TO_ADDRESS=0xYourEvmAddress
SOLANA_PAY_TO_ADDRESS=YourSolanaAddress
```

Then deploy anywhere that runs Node, set `PUBLIC_BASE_URL` to your public origin so the 402 `resource` field is right, and submit that origin to [x402scan.com](https://x402scan.com) / the x402 Bazaar / [agentic.market](https://agentic.market) — they read `/.well-known/x402` and list you automatically.

## Next

- [API reference](api.md) — every parameter and response field
- [For AI agents](agents.md) — discovery, MCP, and the skill.md contract
- [`examples/curl.md`](https://github.com/nirholas/x402-shop-scout/blob/main/examples/curl.md) — the raw HTTP walkthrough
